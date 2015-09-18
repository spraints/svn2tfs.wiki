#### Introduction ####
Before the svn2tfs utility can properly migrate data from subversion to TFS, it needs to know which user account maps to each system.  To do this, svn2tfs uses a mapping file (XML) that allows you to specify the subversion user name and the TFS username.  Below outlines the structure of the file.

#### User Mapping Template ####
Below is an example of the mapping document.  You need to create a file with these contents and add each user that requires mapping from subversion to TFS:

    <?xml version="1.0"?>
    <ArrayOfUserMap xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">
        <UserMap>
            <SvnUserName>svnusername</SvnUserName>
            <TfsUserName>tfsusername</TfsUserName>
        </UserMap>
    </ArrayOfUserMap>