This is a draft API design for SparkleLib.SparkleRepo, so different backends and frontends can be easily implemented.
***
```shell
public SparkleRepo (string path);

public readonly string Name;
public readonly string RemoteName;
public readonly string Domain;
public readonly string Description;
public readonly string LocalPath;
public readonly string RemoteUrl;
public readonly string UserName;
public readonly string UserEmail;

public string Revision { get; };
public bool HasUnsyncedChanges { get; };
public bool IsSyncing { get; };
public bool IsSyncingUp { get; };
public bool IsSyncingDown { get; };
public bool IsPolling { get; };
public bool IsBuffering { get; };

public abstract void SyncDown ();
public abstract void SyncUp ();

public abstract bool CheckForLocalChanges ();
public abstract bool CheckForRemoteChanges ();

public event LocalChangesDetected;
public event NoLocalChangesDetected;
public event RemoteChangesDetected;
public event SyncUpStarted;
public event SyncUpFinished;
public event SyncUpFailed;
public event SyncDownStarted;
public event SyncDownFinished;
public event SyncDownFailed;

public abstract List<ChangeSet> GetChangeSets (int count);

public static bool IsRepo (string path);
```

This is a draft API design for SparkleLib.SparkleFetcher, so different backends and frontends can be easily implemented.
***
```shell
public SparkleFetcher (string url, string target_folder);

public abstract bool Start ();

public event Started;
public event Finished;
public event Failed;
```