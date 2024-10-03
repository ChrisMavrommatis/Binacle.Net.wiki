

## Rate Limiter
As mentioned earlier, when the Service Module is activated, it introduces rate limiting on the calculation endpoints. While the rate limiter is preconfigured with default settings, these can be customized to fit your needs.

Here's a look at the `RateLimiter.json` file:

```json
{
  "RateLimiter": {
    "Anonymous" : "SlidingWindow::10/60-10"
  }
}
```

This rate limiter applies only to anonymous users, and it functions globally rather than per user. For example, if it's set to 10 requests per minute, this means that all users—collectively—can only make a total of 10 requests per minute, not per individual.

### Configuration
The limiter format is as follows `{RateLimiterType}::{RateLimiterConfiguration}`
Each rate limiter type has a certain configuration format.
The following rate limiter types are supported
- Fixed Window (`FixedWindow`)
- Sliding Window (`SlidingWindow`)

### Fixed Window
The Fixed Window limiter enforces a fixed number of requests over a defined time period. This means a constant limit is applied, regardless of when requests are made within the window.

The configuration format is: `{Number of requests}/{Time in seconds}`.

In the example `FixedWindow::10/60`

- FixedWindow: This means the limiter is using the fixed window strategy.
- 10: This is the number of allowed requests within the time window.
- 60: This is the duration of the time window, in seconds.

### Sliding Window
The Sliding Window rate limiter is a more adaptive alternative to the Fixed Window approach. 
It allows smoother traffic distribution by dividing the time window into smaller segments, reducing the chance of sudden bursts or idle periods in request handling.

The configuration format is: `{Number of requests}/{Time in seconds}-{Number of segments}`

In the example `SlidingWindow::100/30-3`
- SlidingWindow: This means the limiter is using the sliding window strategy.
- 100: This is the number of allowed requests within the time window.
- 60: This is the duration of the time window, in seconds.
- 3: 3 Segments in total in the in the 60 second time window.

This configuration makes it so that requests processed in expired segments are recycled into the current segment, leading to smoother request handling.