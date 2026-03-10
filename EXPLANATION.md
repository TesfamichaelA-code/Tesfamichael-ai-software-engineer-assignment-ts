# Explanation

## What was the bug?

when the api:true flag was set in `HttpClient.request()` the token refresh logic failed to handle a specific case which involved `oauth2Token` being a regular object, meaning it wasn't an instance of `OAuth2Token` and wasn't `null`.

## Why did it happen?

```ts
if (!this.oauth2Token || (this.oauth2Token instanceof OAuth2Token && this.oauth2Token.expired))
```
This condition misses the case where oauth2Token exists but is not actually an instance of OAuth2Token.

## Why does your fix solve it?

```ts
if (!(this.oauth2Token instanceof OAuth2Token) || this.oauth2Token.expired)
```
Now the refresh runs in two situations: -when the token is not an OAuth2Token instance (covers null and plain objects)

                                        -when the token is an instance but expired

## One edge case the tests don't cover

One edge case is when `expiresAt` is exactly the current time.
```ts
get expired(): boolean {
    const now = Math.floor(Date.now() / 1000);
    return now >= this.expiresAt;
}
```
If `expiresAt` equals `now`, the token is treated as expired and a refresh runs. This boundary is hard to test because timing can change between setting the token and calling `request()`, which could make the test flaky.
