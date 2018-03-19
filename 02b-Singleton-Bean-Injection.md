The idea of singletons in DI is simple: If we have beans that are automatically injected, why not give the possibility to name them, so you get the exact same instance when using the same name even in multiple injections.

This principle helps a lot in loose coupling to centralized features, but also helps object count down when injecting something completely stateless that is meaningless to have around multiple times.

