# Usage

To use the addon, you must click on File>Import and click on either of the importers for OME or OMZ.\
![_ (Unsaved) - Blender 4 1 9_7_2024 10_05_29 PM](https://github.com/user-attachments/assets/e7cf42a4-ca0e-4576-b5a2-b1ad54b42ede)

Here we will use the OME Importer as an example.

Once you have clicked on 'PS2/PS3 Yakuza OME (chara and multimesh)', you will be greeted by this window\
![Blender File View 9_7_2024 10_06_08 PM](https://github.com/user-attachments/assets/3adcb789-b077-4f59-b251-d54c2c04c194)\
NOTE: You will have to navigate to the folder/directory where the file is in.

You will see 12 options:

1) **Load Armature**: Enabled by default, if disabled, will not load the armature.

2) **Load UV**: Enabled by default, if disabled, will not load the mesh UV.

3) **Load Normals**: Enabled by default, if disabled, will not load the mesh normals.

4) **Generate Materials**: Enabled by default, if disabled, will not generate a basic material node for the mesh.

5) **Fix orientation**: Enabled by default, if disabled, will not correct the orientation of the mesh,uv,armature and the mesh normals

If set to True (Enabled by default).\
![_ (Unsaved) - Blender 4 1 9_7_2024 10_08_24 PM](https://github.com/user-attachments/assets/6457438c-e8fc-4d68-b8a0-d3d7fa466616)

Else it will revert the mesh and other related data to how it originally was.\
![_ (Unsaved) - Blender 4 1 9_7_2024 10_08_57 PM](https://github.com/user-attachments/assets/01de133c-6e85-4b2e-ad15-75d86dba3e14)


6) **Debug data**: Disabled by default, if enabled it will print debug data to console.\
![Screenshot 2024-09-07 222310](https://github.com/user-attachments/assets/65f2d2cc-7ada-42b3-a4bf-e3d7cfc2f016)

7) **Load Physics Data**: Enabled by default, if disabled, will not load the physics data of the mesh if available.

8) **Load Origin points**: Enabled by default, if disabled, will not load the origin points.

9) **Texture Directory**: For stage texture importing. Input the path to where the extracted textures reside at.\
``Example: E:\Media3\Arc\extracted\ST_SERENA1.arc.unpack\MEDIA\STAGE\ST_SERENA1\ST_SERENA1.DAT.unpack\ ``\
(make sure to add the "\\" at the end of the file)

10) **Image Name**: For stage texture importing, type the "common name" of the image.\
Example: From the 2 images, 1-0_0.png and 1-0_1.png, "1-0_" is common, the next number is an iterated value and will be made automatically.

11) **Image Format**: For stage texture importing, Type the format of the image with the "." at the start.\
``Example: .png``

12) **TXB filepath**: For stage texture importing. Input the path to where the TXB file resides at.\
``Example: E:\Media3\Arc\extracted\ST_SERENA1.arc.unpack\MEDIA\STAGE\ST_SERENA1\ST_SERENA1.DAT.unpack\1-0.TXB ``


