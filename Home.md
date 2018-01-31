### How second level cache works?
1. Hibernate have first level cache mechanism by default which can’t be disabled, however it can be evicted from the cache.
2. Hibernate first level cache is of session scoped, so when the session closed it loads data from database again.
3. Hibernate second level cache has session factory scoped ie. Data will be cached until the time to live time elapsed.
4. Hibernate second level caching have support for method level caching as well as entity level caching mechanism.
### Method level caching
5. If the method is annotated with @Cacheable, the returned value of a method is cached, and for successive call to that method, data will be returned through cache. So, Actual method will not be called. You can give key name for that cache but it is optional.
6. If you want to evict data from cache you can annotate the method with @CacheEvict which will remove one or all the data for given cache based on your argument given in @CacheEvict method.
7. If you want to change the content of the cache but not evict, you can annotate method with @CachePut. The method will always executed and the result will be stored in a cache.
### Entity Level Caching
1. Whenever hibernate session try to load an entity, the very first place it look for cached copy of entity in first level cache (associated with particular hibernate session).
2. If cached copy of entity is present in first level cache, it is returned as result of load method.
3. If there is no cached entity in first level cache, then second level cache is looked up for cached entity.
4. If second level cache has cached entity, it is returned as result of load method. But, before returning the entity, it is stored in first level cache also so that next invocation to load method for entity will return the entity from first level cache itself, and there will not be need to go to second level cache again.
5. If entity is not found in first level cache and second level cache also, then database query is executed and entity is stored in both cache levels, before returning as response of load() method.
6. Second level cache validate itself for modified entities, if modification has been done through hibernate session APIs.
7. If some user or process make changes directly in database, the there is no way that second level cache update itself until “timeToLiveSeconds” duration has passed for that cache region. In this case, it is good idea to invalidate whole cache and let hibernate build its cache once again. You can use below code snippet to invalidate whole hibernate second level cache.