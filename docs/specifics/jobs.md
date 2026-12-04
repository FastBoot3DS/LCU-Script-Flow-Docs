# Jobs (`Job`)

The `Job` type (ID `36`, internal class `SVarJob`) represents a handle to a mission/job node in the game's `JobManager` / `JobTree` hierarchy.

---

## Lookups & Conversions

| Action | Inputs | Output | Description |
| :--- | :--- | :--- | :--- |
| `Job()` | `Text` name | `Job` | Looks up a `Job` by name |
| `Text()` | `Job` | `Text` | Gets the name of the specified `Job` |
| `Job_This()` | — | `Job` | Returns the `Job` that owns the currently running script |
| `Job_GetParent()` | `Job` | `Job` | Returns the parent `Job` in the job tree |
| `Job_GetChild()` | `Job`, `Text` childName | `Job` | Finds a child `Job` by name under the specified `Job` |
| `Job_ExistsInLevel()` | `Job` | `Bool` | Checks if the specified `Job` exists in the current level |

---

## Lifecycle & Control

| Action | Inputs | Output | Description |
| :--- | :--- | :--- | :--- |
| `Job_Start()` | `Job` | — | Starts the specified `Job` |
| `Job_Stop()` | `Job` | — | Stops the specified `Job` |
| `Job_IsRunning()` | `Job` | `Bool` | Checks if the specified `Job` is currently running |
| `Job_InStartup()` | — | `Bool` | Returns `true` if the `JobManager` is currently in startup |
| `Job_StartupLock()` | `Bool` lock | — | Takes (`true`) or releases (`false`) the startup lock for the current `Job` while in startup |
| `Job_Break()` | — | — | Debug break hook (no-op in release builds) |
| `Job_Debug()` | `Text` msg | — | Outputs a job debug message |

---

## Mutexes

Jobs can acquire a shared mutex via `JobMutexComponent` to prevent conflicting jobs/missions from running at the same time:

| Action | Inputs | Output | Description |
| :--- | :--- | :--- | :--- |
| `Job_LockMutex()` | `Job`, `Bool` lock | `Bool` | Locks (`true`) or unlocks (`false`) the mutex for `Job`; returns `true` on success |
| `Job_HasMutex()` | `Job` | `Bool` | Checks if the specified `Job` currently holds the mutex |
| `Job_IsMutexLocked()` | — | `Bool` | Returns `true` if the job mutex is currently locked |
| `Job_GetMutexJob()` | — | `Job` | Returns the `Job` that currently holds the mutex |

---

## Values & Script Communication

| Action | Inputs | Output | Description |
| :--- | :--- | :--- | :--- |
| `Job_GetValue()` | `Job`, `Text` key | `Any` | Reads a named job value (hashed internally as `Hash` or looked up by `Text`) |
| `Job_SetValue()` | `Job`, `Text` key, `Any` value | — | Sets a named job value |
| `Job_ScriptGetVar()` | `Job`, `Text` varName | `Any` | Reads a variable from the `Job`'s `ScriptContext` |
| `Job_ScriptSetVar()` | `Job`, `Text` varName, `Any` value | — | Sets a variable in the `Job`'s `ScriptContext` |
| `Job_ScriptNotify()` | `Job`, `Text` funcName, ? `#Flags` args | — | Invokes a `Function` by name on the `Job`'s `ScriptContext` with optional arguments |

### `Job_ScriptNotify()`
```sf
Job_ScriptNotify(Job job, Text funcName, ...);
job.ScriptNotify(Text funcName, ...);

// Example:
Job_ScriptNotify(childJob, "OnStageCleared", 1);
```
Finds a `Function` named `funcName` in `job`'s script context, pushes any extra arguments after `funcName`, and executes it.

---

## Example

```sf
Job currentJob(Job_This());
Job subJob;

State StartSubJob() {
    Actions {
        subJob = currentJob.GetChild("ChaseSegment");

        if (subJob.ExistsInLevel() AND NOT subJob.IsRunning()) {
            subJob.Start();
            Job_ScriptSetVar(subJob, "targetCount", 3);
        }
    }
}

StartSubJob();
```
