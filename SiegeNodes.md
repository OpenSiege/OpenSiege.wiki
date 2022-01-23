# Siege Nodes

Siege Nodes (SNO) are the building blocks of Dungeon Siege regions. They are comprised of modelled geometry, doors, spots, and walkable flags that are created using the SiegeMax toolkit.


## Doors

Doors are used to connect different nodes together like lego blocks in the world and are aligned to an edge of 3d geometry that are stored as matrices. Each door is given an id as visualized below in Siege Editor:

[[https://github.com/OpenSiege/OpenSiege/blob/vsgXchange/docs/wiki/img/t_xxx_flr_04x04-v0.sno.png]]

When placing a node in Siege Editor you will see the door lined up on an edge with an arrow denoting a direction:

[[https://github.com/OpenSiege/OpenSiege/blob/vsgXchange/docs/wiki/img/node_connect_example.png]]

The nodes will be snapped together and you will end up with a node connection between Doors 4 and 1:

[[https://github.com/OpenSiege/OpenSiege/blob/vsgXchange/docs/wiki/img/node_connect_example_complete.png]]

Siege Editor will snap the edges together and generate a gas entry in the region files that take reference the nodes being connected and the doors that make up the final connection:

```
[t:snode,n:0x6e3b510e]
{
    b bounds_camera = true;
    b camera_fade = false;
    x guid = 0x6E3B510E;
    x mesh_guid = 0x00200619;
    x nodelevel = 0xFFFFFFFF;
    x nodeobject = 0xFFFFFFFF;
    x nodesection = 0x00000001;
    b occludes_camera = true;
    b occludes_light = true;
    texsetabbr = grs01;
    [door*]
    {
        i fardoor = 4;
        x farguid = 0xD67CD4FA;
        i id = 1;
    }
}
[t:snode,n:0xd67cd4fa]
{
    b bounds_camera = true;
    b camera_fade = false;
    x guid = 0xD67CD4FA;
    x mesh_guid = 0x00200619;
    x nodelevel = 0xFFFFFFFF;
    x nodeobject = 0xFFFFFFFF;
    x nodesection = 0xFFFFFFFF;
    b occludes_camera = true;
    b occludes_light = true;
    texsetabbr = grs01;
    [door*]
    {
        i fardoor = 1;
        x farguid = 0x6E3B510E;
        i id = 4;
    }
}
```

## Assembling a Region

When loading a Region the bare minimum requires a ``nodes.gas`` file that is located at
```
/world/maps/<world_name>/regions/<region_name>/terrain_nodes/nodes.gas
```

The file gets passed to the [ReaderWriterSiegeNodeList](https://github.com/OpenSiege/OpenSiege/blob/vsgXchange/src/osgPlugins/ReaderWriterSiegeNodeList.cpp)

### ReaderWriterSiegeNodeList

 





