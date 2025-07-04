# Cache Locking Pattern Implementation

This document explains the implementation of a distributed locking cache pattern that prevents cache stampede and ensures data consistency.

## Overview

The locking cache pattern ensures that when multiple concurrent requests miss the cache for the same key, only the first request loads data from the database while others wait for the cache to be populated. This prevents:

- **Cache Stampede**: Multiple requests hitting the database simultaneously
- **Race Conditions**: Inconsistent data being cached
- **Resource Waste**: Unnecessary database load

## How It Works

### 1. Cache Hit
- If data exists in cache, return immediately
- No locking required

### 2. Cache Miss
- First request attempts to acquire a distributed lock using Redis
- If lock acquired:
  - Double-check cache (another thread might have populated it)
  - Load data from database if still missing
  - Cache the data with TTL and jitter
  - Release lock
- If lock acquisition fails:
  - Wait for cache to be populated by polling
  - Return cached data once available
  - Fallback to direct database query if timeout

## Key Components

### CacheService
Enhanced utility class that provides:
- `getWithLock()`: Main method implementing the locking pattern
- `set()`: Set cache with TTL and jitter
- `invalidate()`: Invalidate cache and associated locks

### RedisLockUtil
Distributed locking utility using Redis:
- `tryLock()`: Attempt to acquire lock
- `waitForLock()`: Wait for lock with retries
- `releaseLock()`: Release lock safely using Lua script

## Usage Examples

### Basic Usage
```java
@Service
public class UserService {
    private final CacheService cacheService;
    
    public User getUser(Long userId) {
        String cacheKey = "user:" + userId;
        
        return cacheService.getWithLock(
            cacheKey,
            3600, // 1 hour TTL
            () -> userRepository.findById(userId).orElse(null)
        );
    }
}
```

### With Custom Jitter
```java
public Project getProject(Long projectId) {
    String cacheKey = "project:" + projectId;
    
    return cacheService.getWithLock(
        cacheKey,
        1800, // 30 minutes TTL
        () -> projectRepository.findById(projectId).orElse(null),
        0.15 // 15% jitter
    );
}
```

### Cache Invalidation
```java
public void updateUser(Long userId, UserUpdateRequest request) {
    // Update user in database
    userService.updateUser(userId, request);
    
    // Invalidate cache
    cacheService.invalidate("user:" + userId);
}
```

## Configuration

### Lock Settings
- **Lock TTL**: 30 seconds (configurable in RedisLockUtil)
- **Retry Wait**: 100ms between retries
- **Max Retries**: 50 attempts (5 seconds total)

### Cache Settings
- **Default Jitter**: 10% of TTL
- **Wait Timeout**: 5 seconds for cache population
- **Poll Interval**: 100ms between cache checks

## Benefits

1. **Prevents Cache Stampede**: Only one request loads data from DB
2. **Ensures Consistency**: All requests get the same data
3. **Reduces Database Load**: Eliminates redundant queries
4. **Handles Failures Gracefully**: Fallback to direct DB query
5. **Configurable**: Adjustable timeouts and retry policies

## Implementation Details

### Lock Key Format
- Cache key: `user:123`
- Lock key: `lock:user:123`

### Double-Check Pattern
After acquiring lock, check cache again to handle race conditions where another thread might have populated the cache.

### Safe Lock Release
Uses Redis Lua script to ensure only the lock owner can release the lock:
```lua
if redis.call('get', KEYS[1]) == ARGV[1] then
    return redis.call('del', KEYS[1])
else
    return 0
end
```

### Jitter Implementation
Adds random variation to TTL to prevent cache avalanche:
```java
long jitter = (long) (baseTtl * jitterPercent);
return baseTtl + ThreadLocalRandom.current().nextLong(0, jitter + 1);
```

## Migration Guide

### Before (Simple Cache-Aside)
```java
public User getUser(Long userId) {
    String cacheKey = "user:" + userId;
    User cached = (User) redisTemplate.opsForValue().get(cacheKey);
    if (cached != null) {
        return cached;
    }
    
    User user = userRepository.findById(userId).orElse(null);
    redisTemplate.opsForValue().set(cacheKey, user, 3600, TimeUnit.SECONDS);
    return user;
}
```

### After (Locking Pattern)
```java
public User getUser(Long userId) {
    String cacheKey = "user:" + userId;
    
    return cacheService.getWithLock(
        cacheKey,
        3600,
        () -> userRepository.findById(userId).orElse(null)
    );
}
```

## Monitoring and Debugging

### Log Levels
- **DEBUG**: Cache hits, lock operations, cache updates
- **INFO**: Cache misses, database loads
- **WARN**: Lock acquisition failures, timeouts

### Key Metrics to Monitor
- Cache hit ratio
- Lock acquisition success rate
- Cache population wait times
- Database query frequency

## Best Practices

1. **Use Appropriate TTL**: Balance freshness with performance
2. **Add Jitter**: Prevent cache avalanche
3. **Handle Null Values**: Consider caching null results
4. **Monitor Performance**: Track cache effectiveness
5. **Test Concurrent Scenarios**: Verify locking behavior under load 