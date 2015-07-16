beehhh, i just want to report a problem, but i can't start an issue?

Some easy to fix but fatal compilation errors in Linux.
In block_reward.cpp and chaingen.cpp , the function get_block_reward() ,
needs an extra dummy argument, otherwise the complier refuses to compile it.
I just added ", 0", and it seams to be working correctly.

And also, the default seed pears are dead, so it can't bootstrap.