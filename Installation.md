## Dependencies

[Sourcemod](https://wiki.alliedmods.net/Installing_SourceMod) (version 1.11.0.6964 or higher)\
[Metamod](https://wiki.alliedmods.net/Installing_Metamod:Source) (version 1.11.0 or higher)\
[LogsTF](https://github.com/F2/F2s-sourcemod-plugins?tab=readme-ov-file#logstf--) - If you upload logs, this is required

## Recommendations

[SrcTV+](https://github.com/dalegaard/srctvplus) - Makes SrcTV send everything; important for PASS Time\
[JumpQOL](https://github.com/chrb22/jumpqol/) - Fixes a lot of issues with blastjumping mechanics in TF2



In the [releases section](https://github.com/p4sstime/p4sstime-server-resources/releases), you can find the .smx file associated with each release. You can insert it into `[YOURSERVERDIRECTORY]/tf/addons/sourcemod/plugins/` and it will be loaded on your SourceMod server.

### Conflicts

If you are running this plugin AND using the 2023 Jump Pack on your client, remove `tf2_deleteroundtimer.smx`. Deleting the round timer directly stops the JACK from spawning.