# Prerequistes
    > Properly network the two new Server Core 2019 Vms
    > SFCONFIG
    > Add DFS1 and DFS2 (the servers to our mgmt all servers)
        > Right Click on all servers and select add server
### File Server Role
    > Install file server role on both DFS1 and DFS2
    > Create 2 shared folders:
        > Enable it:
 * [[Network Managment]]
        
    > On computer management on DFS1 --> Go to shares --> and create a new shared drive with a folder path C:\dfs1 and only allow admins full access and others read-only access.
    
    > Do the same for DFS2
### Testing to make sure it works
    > In powershell run:
        > dir \\dfs1-noahstiles\dfs1\
        > echo "TestFile" > \\dfs1-noahstiles\dfs1\dfs1.txt
        > dir \\dfs2-noahstiles\dfs2\
        > echo "testfile2" > \\dfs2-noahstiles\dfs2\dfs2.txt
        > cat these
    