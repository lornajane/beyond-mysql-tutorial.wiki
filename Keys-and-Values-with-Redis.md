Try these steps for working with Redis

## Getting Started

1. Connect to `redis-cli`

2. Set a `counter` to 1

3. Get a list of all the keys in redis, and then the value of your `counter` key if it is listed.


## Increments and Expiry

4. Set the counter to 1 again, and set it to expire in 15 seconds.

5. Increment the counter

6. Keep incrementing the counter.  What happens when the key expires?


## Sorted Sets

7. Create a sorted set, put three values in with different scores

8. Fetch the highest scoring item

9. Add a new item with a higher score and check that the same command now returns this new item 
