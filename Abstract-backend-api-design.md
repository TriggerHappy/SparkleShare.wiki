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

Suggestion for a slightly different way of designing the API.

```
class SparkleRepo {
	public static bool IsRepo (string path);

	public SparkleRepo (string path);

	/* GetConfigItem: used to retrieve metadata associated with the repo,
	 * e.g. Name, RemoteName, Description, LocalPath, RemoteUrl, etc.
	 */
	public string GetConfigItem(string name);

	/* a string representing the current revision, or null if the underlying
	 * repo has no such concept.
	 */
	public string Revision { get; };

	/* underlying repo can be in a number of sync states, and we can ask it to 
	 * transition into one of those states. If the transition can't happen
	 * immediately, the RequestSyncStatusChange() should fail immediately.
	 * Otherwise, you get an event callback
	 */
	enum SyncStatus { State_Quiet, State_Error, State_SyncUp, State_SyncDown };
	public SyncStatus CurrentState { get; };
	public abstract bool RequestSyncStatusChange (SyncStatus new_status);
	public event SyncStatusChange;

	/* the repo itself has state too - it might have local or remote changes.
	 * This RepoStatusChange event fires when the state changes, otherwise
	 * you can look at CurrentRepoStatus. If the repo needs to be polled,
	 * CurrentRepoStatus will not change until you ask it to poll.
	 */
	enum RepoStatus { Changed_None, Changed_Error, Changed_Local, Changed_Remote, Changed_Conflicts };
	public RepoStatus CurrentRepoStatus { get; };
	public event RepoStatusChange;
	
	public bool RequestLocalRepoStatus();
	public bool SuggestLocalChanged();
}

// this interface implemented by repos that can / must be polled
interface ISparkleRepoPollable {
	/* asks the repo to look again at what its status is. This could take
	 * a while, so this ends up firing RepoStatusChange if something did
	 * happen. */
	public bool RequestRemoteRepoStatus ();
}

// this interface implemented by repos that can / must be event driven
interface ISparkleRepoEventDriven {
	/* give the backend a hint at what the status actually is - e.g. did
	 * we detect local file changes via inotify, did we get a message
	 * from the server that remote changes are pending.
	 */
	public bool SuggestRemoteChanged();
}

// this interface implemented by repos that can meaningfully produce
// changesets 
interface ISparkleRepoHistory {
	public List<ChangeSet> GetChangeSets (int count);
}

// this interface implemented by repos that can resolve conflicts.
interface ISparkleRepoConflicts {
	public List<Conflicts> GetConflicts (int count);
	
	enum ConflictResolution { Resolve_LocalWins, Resolve_RemoteWins, Resolve_RenameLocal, Resolve_RenameRemote };
	public ResolveConflict (string path, ConflictResolution method);
}
```
***
This is a draft API design for SparkleLib.SparkleFetcher, so different backends and frontends can be easily implemented.
***
```shell
public SparkleFetcher (string url, string target_folder);

public abstract bool Start ();

public event Started;
public event Finished;
public event Failed;
```