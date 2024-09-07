# When using the importer, keep these in mind.
Since this is a very new release of the importer, it can be prone to some bugs/ errors

## Possible bugs/Issues:
1) Normals may be messed up , this is due to the shoddy way it parses it for Blender (will be fixed).
2) UVs may be below the the UV region, does not cause bugs but could be annoying.
3) Load times are long for certain mesh types
4) Currently there is no automatic assigning of materials to imported OME/OMZ meshes (will also be fixed).
5) No identifiable names for the imported meshes/ mesh collections.
6) Bones may or may not be visible at first, sometimes can also obstruct the view of the mesh.

## Possible Errors:
1) Mesh import can fail due to invalid subheader, or unsupported subheaders like 'MDBP' etc.
2) Mesh import can fail due to invalid mesh row count length, which could either a wrong file or an unsupported file.
3) Mesh import could also fail due to parsing errors or blender related errors, which could be easy to fix or not so easy to fix.

