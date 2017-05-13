Channel names are hardcoded in source code [nfsuserver2.cpp](https://github.com/HarpyWar/nfsuserver/blob/master/nfsuserver/nfsuserver2.cpp#L1516-L1544), so you should recompile a server to change them.

```
strcpy(room->Name, "A.LAN"); 
Server.Rooms.AddRoom(room); 
room=(RoomClass*)calloc(1, sizeof(RoomClass)); 
room->IsGlobal=true; 
strcpy(room->Name, "B.LAN"); 
Server.Rooms.AddRoom(room); 
room=(RoomClass*)calloc(1, sizeof(RoomClass)); 
room->IsGlobal=true; 
strcpy(room->Name, "C.LAN"); 
Server.Rooms.AddRoom(room); 
room=(RoomClass*)calloc(1, sizeof(RoomClass)); 
room->IsGlobal=true; 
strcpy(room->Name, "D.LAN"); 
Server.Rooms.AddRoom(room); 
room=(RoomClass*)calloc(1, sizeof(RoomClass)); 
room->IsGlobal=true; 
strcpy(room->Name, "E.LAN"); 
Server.Rooms.AddRoom(room); 
room=(RoomClass*)calloc(1, sizeof(RoomClass)); 
room->IsGlobal=true; 
strcpy(room->Name, "F.LAN"); 
Server.Rooms.AddRoom(room); 
room=(RoomClass*)calloc(1, sizeof(RoomClass)); 
room->IsGlobal=true; 
strcpy(room->Name, "G.LAN"); 
Server.Rooms.AddRoom(room); 
room=(RoomClass*)calloc(1, sizeof(RoomClass)); 
room->IsGlobal=true; 
strcpy(room->Name, "H.LAN"); 
Server.Rooms.AddRoom(room);
```

`ABCDEFGH` are prefixes for different game types, it can not be removed.

Spaces are not allowed in names, so use underline `_` instead. Otherwise a name part after a space will be truncated.
