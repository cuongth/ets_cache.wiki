### ets_maxsize

In ets_cache app, there are 2 gen_server: cache_server, check_server. Each gen_server have one private ets table.

Table in check_server keep {Key, Accesses, StartTime, RemainTime} : bronzeboyvn_check_server table

Table in cache_server keep {Key, Value} elements : bronzeboyvn_cache_server table

These tables will not be real-time shrunken.
We check size of bronzeboy_cache_server whenever user set {Key, Value}.

```erlang
    check_memsize(ValueEts, Size) ->
        F = fun (X) ->
            case X of
                {memory, _} -> true;
                _ -> false
            end
        end,
        [{_, H}|_] = lists:filter(F, ets:info(ValueEts)),
        %% size of table in cache_server
        ValueSize = H * erlang:system_info(wordsize),
        if
            ValueSize > Size -> over; %% we will shrink table
            true -> ok
        end.
```

That is the reason I use

```erlang
    Size = MaxSize/2
```

to decide if we shrink 2 tables.

### ets_threshold

After tables have been shrunken, we check size of bronzeboyvn_cache_server with

```erlang
    Size = MaxSize*Threshold/2
```

If check_memsize is still over, we sort elements {Key, Accesses, StartTime, RemainTime} of bronzeboyvn_check_server by weight, then delete light elements until size of bronzeboyvn_cache_server doesn't exceed MaxSize*Threshold/2.

### ets_weight

```erlang
    weight(Key) = Accesses*EtsWeight + StartTime + RemainTime
```