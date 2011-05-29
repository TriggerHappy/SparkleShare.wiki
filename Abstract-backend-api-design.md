Current API implementation:

```
        public readonly SparkleBackend Backend;
        public readonly string LocalPath;
        public readonly string Name;
        public string RemoteName { get }
        public bool IsBuffering { get; }
        public bool IsPolling { get; }
        public bool ServerOnline { get; }
        public SyncStatus Status { get; }
        public string Domain { get; }
        public void Dispose ()
        public void DisableWatching ()
        public void EnableWatching ()
        protected void OnConflictResolved ()

        public delegate void SyncStatusChangedEventHandler (SyncStatus new_status);
        public event SyncStatusChangedEventHandler SyncStatusChanged;

        public delegate void NewChangeSetEventHandler (SparkleChangeSet change_set, string source_path);
        public event NewChangeSetEventHandler NewChangeSet;

        public delegate void ConflictResolvedEventHandler ();
        public event ConflictResolvedEventHandler ConflictResolved;

        public delegate void ChangesDetectedEventHandler ();
        public event ChangesDetectedEventHandler ChangesDetected;

        // Methods that need to be implemented
        **public abstract bool AnyDifferences { get; }**
        **public abstract string Identifier { get; }**
        **public abstract string CurrentRevision { get; }**
        **public abstract bool SyncUp ();**
        **public abstract bool SyncDown ();**
        **public abstract bool HasUnsyncedChanges { get; set; }**

        public virtual bool CheckForRemoteChanges ()
        public virtual List<SparkleChangeSet> GetChangeSets (int count)
        public virtual bool UsesNotificationCenter { get; }
        public virtual void CreateInitialChangeSet ()
```





This is a draft API design for SparkleLib.SparkleRepo, so different backends and frontends can be easily implemented.
***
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