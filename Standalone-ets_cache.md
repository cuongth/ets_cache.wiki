Clone source code from *boss_branch*, then add following module

    -module (my_cache_adapter_ets).
    -author('bronzeboyvn@gmail.com').

    -export([init/1, start/0, start/1, stop/1, terminate/1]).
    -export([get/3, set/5, delete/3]).

    -spec start() -> {'ok', pid()}.
    -spec start(_) -> {'ok', pid()}.
    -spec stop(_) -> 'ok'.
    -spec init(_) -> {'ok',pid()} | {'error', string()}.
    -spec terminate(pid()) -> 'ok'.
    -spec get(pid(),atom() | string() | number(),_) -> 'undefined' | any().
    -spec set(pid(),atom() | string() | number(),_,_,non_neg_integer()) -> 'ok'.
    -spec delete(pid(),atom() | string() | number(),_) -> 'ok'.
    -spec term_to_key(atom() | string() | number(),_) -> string().
    
    start() ->
        {ok, CheckPid} = check_server:start_link(),
        {ok, CachePid} = cache_server:start_link([{checkpid, CheckPid}]),
        {ok, CachePid}.
    
    start(Options) ->
        {ok, CheckPid} = check_server:start_link(Options),
        {ok, CachePid} = cache_server:start_link([{checkpid, CheckPid} | Options]),
        {ok, CachePid}.
    
    stop(Conn) ->
        cache_server:stop(Conn),
        ok.
    
    init(Options) ->
        case proplists:get_value(ets_cachepid, Options, error) of
            error ->
                {error, "boss_cache_adapter_ets hasn't started ets_cache"};
            Conn ->
                {ok, Conn}
        end.
    
    terminate(Conn) ->
        ok.
    
    get(Conn, Key) ->
    case cache_server:get(Conn, Key) of
        <<>> ->
            undefined;
        Bin ->
            binary_to_term(Bin)
    end.
    
    set(Conn, Key, Val, TTL) ->
        ValBin = term_to_binary(Val),
        cache_server:set(Conn, Key, ValBin, TTL).
    
    delete(Conn, Prefix, Key) ->
        cache_server:delete(Conn, Key).

Usage:

    Options = [{ets_maxsize, 3*1024}, {ets_threshold, 0.85}, {ets_weight, 30}].
    {ok, Conn} = my_cache_adapter_ets:start(Options).
    my_cache_adapter_ets:set(Conn, "Key010", "Val10", 60).
    my_cache_adapter_ets:set(Conn, "Key011", "Val11", 60).
    my_cache_adapter_ets:set(Conn, "Key012", "Val12", 60).
    my_cache_adapter_ets:get(Conn, "Key011").
    my_cache_adapter_ets:set(Conn, "Key013", "Val13", 60).
    my_cache_adapter_ets:get(Conn, "Key010").
    my_cache_adapter_ets:set(Conn, "Key014", "Val14", 60).
    my_cache_adapter_ets:set(Conn, "Key015", "Val15", 60).
    my_cache_adapter_ets:delete(Conn, "Key015").

    my_cache_adapter_ets:stop(Conn).

TODO: Which current version, we access private ets table through *gen_server*, if we use a pool of connections, it doesn't give great performance. Loïc Hoguin, author of cowboy server, recommended me to use public ets table without gen_server wrapper. I'll think about it to improve.