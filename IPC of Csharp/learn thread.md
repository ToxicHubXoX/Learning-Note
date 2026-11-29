# Inter-Process Communication for C#

- Tutorial:
    - [[C#] .NET で NamedPipe を使ってプロセス間通信 (IPC) を行う (WPFサンプル)](http://qiita.com/kobayashi_stmn/items/7de42805eba009deebaa)
    - [What is the simplest method of inter-process communication between 2 C# processes?](https://stackoverflow.com/questions/528652/what-is-the-simplest-method-of-inter-process-communication-between-2-c-sharp-pro)
    - [How to: Use anonymous pipes for local interprocess communication](https://learn.microsoft.com/en-us/dotnet/standard/io/how-to-use-anonymous-pipes-for-local-interprocess-communication)
    - [C#でプロセス間通信（IPC通信）](https://araramistudio.jimdofree.com/2020/05/11/c-%E3%81%A7%E3%83%97%E3%83%AD%E3%82%BB%E3%82%B9%E9%96%93%E9%80%9A%E4%BF%A1-ipc%E9%80%9A%E4%BF%A1/)
    - [IpcChannel Class](https://learn.microsoft.com/ja-jp/dotnet/api/system.runtime.remoting.channels.ipc.ipcchannel?view=netframework-4.8.1)
    - [System.IO.MemoryMappedFiles](https://learn.microsoft.com/en-us/dotnet/api/system.io.memorymappedfiles?view=net-10.0)
    - [MemoryMappedFileIPC](https://github.com/Phylliida/MemoryMappedFileIPC)
- Learning reason: For make a multi subprocess app, I should solve the problem of Communication between processes.

# Inter-Process Communication

IPC is using between multi-process when they need to switch each data.

## Local Inter-Process Communication

### System.IO.Pipes (.NET)

### NamedPipe (Custom Method/Class)

### System.IO.MemoryMappedFiles (SharedMemory)

### MemoryMappedFileIPC (Derived Lib by System.IO.MemoryMappedFiles)

## Remoting Inter-Process Communication

### System.Runtime.Remoting.Channels
