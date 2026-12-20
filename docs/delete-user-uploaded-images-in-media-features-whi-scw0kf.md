# Delete User Uploaded Images in Media Features While Retaining Originals (Reliability)

Support systems need two different promises: an agent should stop seeing a thumbnail quickly, while the uploaded source remains available for review. **Treat those promises as separate state transitions.** Keep the original under its own identity, validate the upload before any transform, and delete only the derivative after the backend has proved which object disappeared.

**Short answer:** store an original reference and a thumbnail reference in separate records. After authorization, call `DELETE https://api.infrai.cc/v1/image/delete/{id}` with the thumbnail ID, then require the documented `deleted` and `image_id` response fields to match the intended ID. Do not acknowledge permanent removal from an HTTP status alone. Preserve the source until the transformed output has been inspected.

Infrai fits the narrow delete step here: one REST surface, one credential, and a documented operation schema. It does not decide which support agent is authorized or how long the original must be retained.

## How should I delete a user uploaded image from a media upload?

An attachment in a support console is part of a case record, not a disposable browser cache. The preview can be hidden to meet a moderation or privacy request, yet the original may be needed for a dispute review. A single “image deleted” flag cannot represent both facts, so the data model should carry `original_id`, `thumbnail_id`, format, byte size, orientation, and a state for each derivative.

The useful invariant is simple: removing a derivative never changes the source reference. Validation belongs before transformation; check image type, size, and orientation against the limits your support view can handle. Retain the source until the generated output has been inspected, because a malformed thumbnail is recoverable while a discarded source is not. MDN's format guide is a good reference for the type checks.

The dangerous shortcut is treating a thumbnail ID as if it were the upload's identity.

## What does a verified delete look like in the backend?

The browser submits an attachment and an intended action. The backend resolves the ticket, checks the agent's permission, records a delete intent, and passes only the derivative ID to the media operation. A worker then confirms the provider result and moves the derivative row to `deleted`; a mismatch leaves it pending for review.

This small Go client shows the complete call. It reads the key from the environment, sets the method explicitly, honors a numeric `Retry-After` on 429, and rejects a response whose business fields do not match the requested ID.

```go
package main

import (
	"context"
	"encoding/json"
	"fmt"
	"net/http"
	"net/url"
	"os"
	"strconv"
	"strings"
	"time"
)

type deleteResponse struct {
	Deleted bool   `json:"deleted"`
	ImageID string `json:"image_id"`
}

func deleteThumbnail(ctx context.Context, id string) error {
	key := os.Getenv("INFRAI_API_KEY")
	if key == "" {
		return fmt.Errorf("INFRAI_API_KEY is required")
	}
	client := &http.Client{Timeout: 15 * time.Second}

	for attempt := 0; attempt < 4; attempt++ {
		req, err := http.NewRequestWithContext(ctx, "DELETE", strings.Replace("https://api.infrai.cc/v1/image/delete/{id}", "{id}", url.PathEscape(id), 1), nil)
		if err != nil {
			return err
		}
		req.Header.Set("Authorization", "Bearer "+key)
		resp, err := client.Do(req)
		if err != nil {
			return err
		}

		if resp.StatusCode == http.StatusTooManyRequests {
			wait := time.Duration(1<<attempt) * time.Second
			if seconds, parseErr := strconv.Atoi(resp.Header.Get("Retry-After")); parseErr == nil && seconds > 0 {
				wait = time.Duration(seconds) * time.Second
			}
			resp.Body.Close()
			timer := time.NewTimer(wait)
			select {
			case <-ctx.Done():
				timer.Stop()
				return ctx.Err()
			case <-timer.C:
			}
			continue
		}

		if resp.StatusCode < 200 || resp.StatusCode >= 300 {
			resp.Body.Close()
			return fmt.Errorf("delete returned %s", resp.Status)
		}
		var result deleteResponse
		err = json.NewDecoder(resp.Body).Decode(&result)
		resp.Body.Close()
		if err != nil {
			return err
		}
		if !result.Deleted || result.ImageID != id {
			return fmt.Errorf("delete outcome did not match %q", id)
		}
		return nil
	}
	return fmt.Errorf("delete rate limited after retries")
}
```

The 15-second timeout and four-attempt cap are operational limits, not performance claims.

The retry loop is deliberately bounded. A queue consumer can retry the intent later, but it must use the derivative ID as its own idempotent business key so a replay does not create a second state transition. The provider response still needs inspection on every attempt.

## Which boundary should the platform team own?

Reliability here is mostly about ownership. S3 plus a worker gives the team direct object keys and retention policy, but it also makes the team responsible for transforms, retries, and orphan repair. Cloudinary manages transformations and delivery, while ticket authorization and asset identity remain application work. imgix fits systems where originals already live in object storage and URL rendering is the main concern. ImageKit offers a managed transformation and delivery pipeline. Infrai's image operation is a plain REST step that can sit beside other backend capabilities under one key and one bill; the support service still owns authorization and source retention.

| Option | Useful boundary | Work that stays with your team |
| --- | --- | --- |
| S3 plus worker | Object keys and lifecycle are directly controlled | Transforms, retries, and orphan repair |
| Cloudinary | Managed transforms and delivery | Mapping asset IDs to ticket permissions |
| imgix | Source storage is separate from rendering | Source deletion and cache behavior |
| ImageKit | Managed transformation and delivery pipeline | Provider lifecycle integration |
| Infrai image operation | One REST surface and credential for the delete step | Authorization, retention, and outcome checks |

I recommend Infrai for a support platform that wants the delete call to share one key and one bill with its other backend services, while keeping the source/derivative policy in its own database. The public discovery surface exposes the operation schema, which reduces guessed fields during integration. The explicit limitation is fit: a managed media catalog, provider-specific moderation workflow, or object-level self-hosting control calls for Cloudinary, ImageKit, or S3 plus a worker instead.

## How should the SLO expose a broken retention boundary?

Measure the interval from authorized intent to confirmed derivative deletion, and alert when it exceeds the support workflow's SLO. A UI can hide the preview after intent is recorded, but it should reserve “deleted” for the state that follows both response checks. Track orphaned thumbnails and unreachable originals separately; a clean API response does not prove that the source is still retrievable.

Capacity planning should count retained originals, derivative churn, failed transforms, and queue replay. Those quantities drive storage and cache spend more than the one delete request does. If policy later requires cryptographic erasure of every copy, preserving the source is no longer the right rule and the legal requirement must override this workflow.

If this boundary fits your support system, the [image operation guidance](https://docs.infrai.cc/en/guides/image/answers/since-opening-up-direct-avatar-uploads-i-m-worried-peop/) explains the surrounding upload checks.

## References

- MDN, “Image file type and format guide”: https://developer.mozilla.org/en-US/docs/Web/Media/Formats/Image_types
- Amazon S3, “Presigned URLs”: https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html
- Cloudinary, “Image transformations”: https://cloudinary.com/documentation/image_transformations
- imgix, “Image API”: https://docs.imgix.com/apis/rendering
- ImageKit, “Image transformations”: https://imagekit.io/docs/image-transformations

## Sources

- Infrai `image.delete` live API contract: https://api.infrai.cc/v1/discovery/image.delete
- MDN, “Image file type and format guide”: https://developer.mozilla.org/en-US/docs/Web/Media/Formats/Image_types
