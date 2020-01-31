```csharp
{
    // first get auth token (one time only)
    // 'API Mode
    var tokn_APIMode = ZohoDocsSDK.GetToken.GetAuthTokenFromBrowser;
    // OR
    // 'Browser Mode
    var tokn_BrowserMode = Await; /* TODO ERROR: Skipped SkippedTokensTrivia *//* TODO ERROR: Skipped SkippedTokensTrivia */
                                                                               // 'set proxy and connection options
    ZohoDocsSDK.ConnectionSettings con = new ZohoDocsSDK.ConnectionSettings() { CloseConnection = true, TimeOut = TimeSpan.FromMinutes(30), Proxy = new ZohoDocsSDK.ProxyConfig() { SetProxy = true, ProxyIP = "127.0.0.1", ProxyPort = 8888, ProxyUsername = "user", ProxyPassword = "pass" } };
    // 'set api client
    ZohoDocsSDK.IClient CLNT = new ZohoDocsSDK.ZClient("xxxxxxxx");

    // 'general
    Await(CLNT.ListAllFiles("folder_id", CategoryEnum._ALL_, 50, 0));
    Await(CLNT.ListAllFolders("folder_id", 50, 0));
    Await(CLNT.ListFilesAndFolders("folder_id", 50, 0));
    Await(CLNT.ListPublicFolder(new Uri("https://www.zoho.com/folder/xxxxxx")));
    Await(CLNT.ListRoot());
    Await(CLNT.ListTags());
    CLNT.RootID();
    System.Threading.CancellationTokenSource cts = new System.Threading.CancellationTokenSource();
    Progress<ZohoDocsSDK.ReportStatus> _ReportCls = new Progress<ZohoDocsSDK.ReportStatus>(ZohoDocsSDK.ReportStatus ReportClass =>
    {
        Console.WriteLine(string.Format("{0}/{1}", (ReportClass.BytesTransferred), (ReportClass.TotalBytes)));
        Console.WriteLine(System.Convert.ToInt32(ReportClass.ProgressPercentage));
        Console.WriteLine(ReportClass.TextStatus);
    });
    Await(CLNT.DownloadPublicFile("https://www.zoho.com/file/xxxxxx", @"c:\\", "fle.zip", _ReportCls, cts.Token));

    // 'single
    // ' [D_] = dir
    // ' [F_] = file
    // ' [FD_] = file & dir
    Await(CLNT.Item("folder_id").D_Copy("folder_id"));
    Await(CLNT.Item("folder_id").D_Create("new folder"));
    Await(CLNT.Item("folder_id").D_List());
    Await(CLNT.Item("folder_id").D_Upload(@"c:\\file.mp4", UploadTypes.FilePath, "file.mp4", null/* TODO Change to default(_) if this is not a reference type */, _ReportCls, cts.Token));
    Await(CLNT.Item("file_id OR folder_id").FD_Delete);
    Await(CLNT.Item("file_id OR folder_id").FD_Move("folder_id"));
    Await(CLNT.Item("file_id OR folder_id").FD_Rename("new folder name"));
    Await(CLNT.Item("file_id OR folder_id").FD_Share(PermissionEnum.@readonly, "12345", null/* TODO Change to default(_) if this is not a reference type */));
    Await(CLNT.Item("file_id OR folder_id").FD_SharesMetadata);
    Await(CLNT.Item("file_id OR folder_id").FD_Trash);
    Await(CLNT.Item("file_id OR folder_id").FD_UnShare);
    Await(CLNT.Item("file_id").F_AddTags(new List<string>() { "tag1", "tag2" }));
    Await(CLNT.Item("file_id").F_Copy("folder_id"));
    Await(CLNT.Item("file_id").F_Download(@"c:\\", "file.zip", null/* TODO Change to default(_) if this is not a reference type */, _ReportCls, cts.Token));
    Await(CLNT.Item("file_id").F_DownloadAsStream(_ReportCls, null/* TODO Change to default(_) if this is not a reference type */));
    Await(CLNT.Item("file_id").F_RemoveTags(new List<string>() { "tag1" }));
    Await(CLNT.Item("file_id").F_RevisionMetadata(RevisionTypeEnum.shared));

    // 'multiple
    Await(CLNT.Items(new List<string>() { "file_id", "folder_id" }).FD_Move("folder_id"));
    Await(CLNT.Items(new List<string>() { "folder_id", "folder_id" }).D_Copy("folder_id"));
    Await(CLNT.Items(new List<string>() { "file_id", "file_id" }).F_Copy("folder_id"));
}

```