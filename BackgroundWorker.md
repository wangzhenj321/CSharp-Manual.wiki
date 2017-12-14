- RunWorkerAsync(Object): Starts execution of a background operation.
  - DoWork: Occurs when RunWorkerAsync is called.
  - Object \-\> DoWorkEventArgs.Argument
- ReportProgress(Int32, Object): Raises the ProgressChanged event.
  - ProgressChanged: Occurs when ReportProgress is called.
  - Object \-\> ProgressChangedEventArgs.UserState
- CancellationPending: Gets a value indicating whether the application has requested cancellation of a background operation.
- RunWorkerCompleted: Occurs when the background operation has completed, has been canceled, or has raised an exception.

## References

1. [Walkthrough: Multithreading with the BackgroundWorker Component (C#)](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/threading/walkthrough-multithreading-with-the-backgroundworker-component)