# Quick Description
The World Shift Manager is a class responsible for relativizing every transform in the scene, relative to the raft's transform.  
This is used to bypass the problem that very large float values tend to get imprecise and thus causing at least render artifacts.  
Currently, the game shifts each time the raft leaves the current chunk (that is when it's coordinates cardinal axis values exceed ChunkSize, which is 1000).

## Why is this a problem for Sharkkit Dedicated?
This approach of overcoming the float inaccuracy relies on everything and everyone staying close to *the* raft, which is difficult if you have *multiple* rafts and it may even be possible to stay on an island while the raft moves away (Vanilla is forcing you back to the raft if the distance gets too high).  
A solution to that would be sending the player shifts that are relative to the player and not some raft and making every location passed to the client being relative to their latest shift point (player).  
While this works for the client, the server also comes into floating point issues when going even further away from the origin, such as physics and AI being unprecise (imagine the shark bytes offset by 1 or 2 blocks).  
Unfortunately this also messes with the way that the world works in Vanilla: There are always only a few chunks around your raft and you never have a global world position. Islands just spawn around you.