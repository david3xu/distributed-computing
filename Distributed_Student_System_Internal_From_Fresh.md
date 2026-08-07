# Distributed Student System with Internal Model Classes

## Build from fresh with consistent names

This guide uses consistent names from the beginning and keeps `Person` and `Student` internal.

## Exact names

| Item | Name |
| --- | --- |
| Solution | `DistributedStudentSystem` |
| Library project, assembly, namespace | `StudentDatabaseDLL` |
| Server project, assembly, namespace | `StudentSystemServer` |
| Client project and namespace | `DesktopClient` |
| Framework | `.NET Framework 4.7.2` |

## Final structure

```text
DistributedStudentSystem
|-- StudentDatabaseDLL
|   |-- Person.cs
|   |-- Student.cs
|   `-- Properties/AssemblyInfo.cs
|-- StudentSystemServer
|   |-- DatabaseInterface.cs
|   |-- DatabaseInterfaceImpl.cs
|   |-- StudentList.cs
|   |-- Program.cs
|   `-- Properties/AssemblyInfo.cs
`-- DesktopClient
    |-- MainWindow.xaml
    `-- MainWindow.xaml.cs
```

# Part A: StudentDatabaseDLL

## Step 1. Create the solution and library

1. In Visual Studio, select **Create a new project**.
2. Choose **Class Library (.NET Framework)**.
3. Set the project name to `StudentDatabaseDLL`.
4. Set the solution name to `DistributedStudentSystem`.
5. Select `.NET Framework 4.7.2`.
6. Create the project.
7. Delete `Class1.cs`.

## Step 2. Verify the library settings

Right-click `StudentDatabaseDLL`, select **Properties**, then verify:

```text
Assembly name: StudentDatabaseDLL
Default namespace: StudentDatabaseDLL
Target framework: .NET Framework 4.7.2
```

## Step 3. Configure friend access in the library

Open:

```text
StudentDatabaseDLL/Properties/AssemblyInfo.cs
```

Add:

```csharp
using System.Runtime.CompilerServices;
```

Add this outside any namespace:

```csharp
[assembly: InternalsVisibleTo("StudentSystemServer")]
```

The value must match the server assembly name exactly.

## Step 4. Create Person.cs

```csharp
namespace StudentDatabaseDLL
{
    internal class Person
    {
        private string name;

        public string Name
        {
            get { return name; }
            set { name = value; }
        }
    }
}
```

## Step 5. Create Student.cs

```csharp
namespace StudentDatabaseDLL
{
    internal class Student : Person
    {
        private int id;
        private string university;

        public int Id
        {
            get { return id; }
            set { id = value; }
        }

        public string University
        {
            get { return university; }
            set { university = value; }
        }

        public override string ToString()
        {
            string info = "The student's name is " + Name + "\n";
            info += "The student's id is " + id + "\n";
            info += "The student's university is " + university;
            return info;
        }
    }
}
```

## Step 6. Build the library

Build the solution and confirm that this file is generated:

```text
StudentDatabaseDLL/bin/Debug/StudentDatabaseDLL.dll
```

# Part B: StudentSystemServer

## Step 7. Create the server project

1. Right-click the solution.
2. Select **Add** > **New Project**.
3. Choose **Console App (.NET Framework)**.
4. Set the project name to `StudentSystemServer`.
5. Select `.NET Framework 4.7.2`.
6. Create the project.

## Step 8. Verify the server settings

Right-click `StudentSystemServer`, select **Properties**, then verify:

```text
Assembly name: StudentSystemServer
Default namespace: StudentSystemServer
Target framework: .NET Framework 4.7.2
```

The assembly name must match:

```csharp
[assembly: InternalsVisibleTo("StudentSystemServer")]
```

## Step 9. Add the mandatory project reference

This step is required. `InternalsVisibleTo` grants access permission, but it does not add a reference to the library.

1. In Solution Explorer, right-click the `StudentSystemServer` project.
2. Select **Add** > **Project Reference**.
3. Under **Projects** > **Solution**, tick `StudentDatabaseDLL`.
4. Select **OK**.
5. Expand `StudentSystemServer` > **References**.
6. Confirm that `StudentDatabaseDLL` appears.

Both mechanisms are required:

```text
Project reference: StudentSystemServer -> StudentDatabaseDLL
Friend access: StudentDatabaseDLL -> InternalsVisibleTo("StudentSystemServer")
```

Without the project reference, this line produces CS0246:

```csharp
using StudentDatabaseDLL;
```

## Step 10. Check StudentSystemServer AssemblyInfo.cs

Open:

```text
StudentSystemServer/Properties/AssemblyInfo.cs
```

Keep the generated file. No `InternalsVisibleTo` entry is required here because `DatabaseInterface` remains public.

Confirm the generated title is consistent:

```csharp
[assembly: AssemblyTitle("StudentSystemServer")]
```

The friend declaration belongs in `StudentDatabaseDLL/Properties/AssemblyInfo.cs`, not here.

## Step 11. Add System.ServiceModel to the server

1. Right-click **References** under `StudentSystemServer`.
2. Select **Add Reference**.
3. Select **Assemblies** > **Framework**.
4. Tick `System.ServiceModel`.
5. Select **OK**.

## Step 12. Create DatabaseInterface.cs

Keep this interface public because `DesktopClient` uses it from another assembly.

```csharp
using System.ServiceModel;

namespace StudentSystemServer
{
    [ServiceContract]
    public interface DatabaseInterface
    {
        [OperationContract]
        int GetNumEntries();

        [OperationContract]
        void GetValuesForEntry(
            int index,
            out string name,
            out int id,
            out string university);
    }
}
```

## Step 13. Create StudentList.cs

```csharp
using StudentDatabaseDLL;
using System.Collections.Generic;

namespace StudentSystemServer
{
    internal static class StudentList
    {
        internal static List<Student> Students()
        {
            List<Student> students = new List<Student>();

            students.Add(new Student
            {
                Name = "Alice",
                Id = 1,
                University = "University A"
            });

            students.Add(new Student
            {
                Name = "Bob",
                Id = 2,
                University = "University B"
            });

            students.Add(new Student
            {
                Name = "Charlie",
                Id = 3,
                University = "University C"
            });

            return students;
        }
    }
}
```

## Step 14. Create DatabaseInterfaceImpl.cs

```csharp
using StudentDatabaseDLL;
using System.Collections.Generic;
using System.ServiceModel;

namespace StudentSystemServer
{
    [ServiceBehavior(
        ConcurrencyMode = ConcurrencyMode.Multiple,
        UseSynchronizationContext = false)]
    public class DatabaseInterfaceImpl : DatabaseInterface
    {
        public int GetNumEntries()
        {
            return StudentList.Students().Count;
        }

        public void GetValuesForEntry(
            int index,
            out string name,
            out int id,
            out string university)
        {
            List<Student> students = StudentList.Students();
            Student student = students[index - 1];

            name = student.Name;
            id = student.Id;
            university = student.University;
        }
    }
}
```

## Step 15. Replace Program.cs

```csharp
using System;
using System.ServiceModel;

namespace StudentSystemServer
{
    internal class Program
    {
        private static void Main(string[] args)
        {
            NetTcpBinding binding = new NetTcpBinding();
            ServiceHost host = new ServiceHost(typeof(DatabaseInterfaceImpl));

            host.AddServiceEndpoint(
                typeof(DatabaseInterface),
                binding,
                "net.tcp://0.0.0.0:8100/StudentService");

            host.Open();
            Console.WriteLine("Student System Server is online.");
            Console.ReadLine();
            host.Close();
        }
    }
}
```

## Step 16. Build and run StudentSystemServer

The solution currently contains two projects:

- `StudentDatabaseDLL` is a class library. It builds `StudentDatabaseDLL.dll` and cannot run by itself.
- `StudentSystemServer` is the console application that must be selected and started.

### Step 16.1. Set StudentSystemServer as the startup project

In **Solution Explorer**:

1. Right-click the `StudentSystemServer` project, not the solution and not `StudentDatabaseDLL`.
2. Select **Set as Startup Project**.
3. Confirm that `StudentSystemServer` appears in **bold**.

If Visual Studio reports that a class library cannot be started, `StudentDatabaseDLL` is still selected. Repeat these steps and select `StudentSystemServer`.

### Step 16.2. Clean and rebuild the solution

1. Stop any current debugging session with `Shift+F5`.
2. Select **Build** > **Clean Solution**.
3. Select **Build** > **Rebuild Solution**.
4. Open **View** > **Error List**.
5. Confirm that there are no build errors, including no `CS0246` error.

The **Output** window should show that both projects built successfully. `StudentDatabaseDLL` builds first because `StudentSystemServer` references it.

### Step 16.3. Start the server

With `StudentSystemServer` shown in bold, use one of these methods:

- Press `Ctrl+F5` to run without debugging. This is the simplest option for this checkpoint.
- Press `F5` to run with debugging.
- Select the green **Start** button on the Visual Studio toolbar.

Do not attempt to run `StudentDatabaseDLL`.

### Step 16.4. Verify the console output

A console window should open and display:

```text
Student System Server is online.
```

The console window must remain open. This line in `Program.cs` keeps the server running:

```csharp
Console.ReadLine();
```

Do not press Enter and do not close the server console while testing `DesktopClient` later.

### Step 16.5. If the console closes immediately

Confirm the end of `Program.cs` is in this order:

```csharp
host.Open();
Console.WriteLine("Student System Server is online.");
Console.ReadLine();
host.Close();
```

`Console.ReadLine()` must appear after `host.Open()` and before `host.Close()`.

### Step 16.6. If the server fails at host.Open()

Port `8100` may already be used by an earlier server process.

1. Stop all Visual Studio debugging sessions with `Shift+F5`.
2. Close any earlier server console windows.
3. Run `StudentSystemServer` again with `Ctrl+F5`.

**Checkpoint:** the online message appears and the server console remains open.

# Part C: DesktopClient

## Step 17. Create the WPF client

1. Add a **WPF App (.NET Framework)** project.
2. Name it `DesktopClient`.
3. Select `.NET Framework 4.7.2`.

## Step 18. Add the client references

Add a project reference from `DesktopClient` to `StudentSystemServer` so the client can use the public `DatabaseInterface`.

Also add the framework reference:

```text
System.ServiceModel
```

Do not add `InternalsVisibleTo("DesktopClient")`. The client does not need access to `Person` or `Student`.

## Step 19. Replace MainWindow.xaml

```xml
<Window x:Class="DesktopClient.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        Title="Student Database" Height="400" Width="600">
    <StackPanel Margin="30">
        <TextBlock Text="Total students"/>
        <TextBox x:Name="StudentCount" IsReadOnly="True" Margin="0,5,0,10"/>

        <TextBlock Text="Student index"/>
        <TextBox x:Name="StudentIndex" Margin="0,5,0,10"/>

        <Button x:Name="SearchButton"
                Content="Search"
                Width="100"
                HorizontalAlignment="Left"
                Click="SearchButton_Click"/>

        <TextBlock Text="Name" Margin="0,15,0,0"/>
        <TextBox x:Name="StudentName" IsReadOnly="True"/>

        <TextBlock Text="ID" Margin="0,10,0,0"/>
        <TextBox x:Name="StudentId" IsReadOnly="True"/>

        <TextBlock Text="University" Margin="0,10,0,0"/>
        <TextBox x:Name="StudentUniversity" IsReadOnly="True"/>
    </StackPanel>
</Window>
```

## Step 20. Replace MainWindow.xaml.cs

```csharp
using StudentSystemServer;
using System;
using System.ServiceModel;
using System.Windows;

namespace DesktopClient
{
    public partial class MainWindow : Window
    {
        private readonly DatabaseInterface database;

        public MainWindow()
        {
            InitializeComponent();

            NetTcpBinding binding = new NetTcpBinding();
            string address = "net.tcp://localhost:8100/StudentService";

            ChannelFactory<DatabaseInterface> factory =
                new ChannelFactory<DatabaseInterface>(binding, address);

            database = factory.CreateChannel();
            StudentCount.Text = database.GetNumEntries().ToString();
        }

        private void SearchButton_Click(object sender, RoutedEventArgs e)
        {
            string name;
            int id;
            string university;
            int index = int.Parse(StudentIndex.Text);

            database.GetValuesForEntry(
                index,
                out name,
                out id,
                out university);

            StudentName.Text = name;
            StudentId.Text = id.ToString();
            StudentUniversity.Text = university;
        }
    }
}
```

# Part D: Run and verify

## Step 21. Run the projects in order

1. Start `StudentSystemServer`.
2. Wait for `Student System Server is online.`
3. Start `DesktopClient`.
4. Confirm the count is `3`.
5. Search with indexes `1`, `2`, and `3`.

## Step 22. Verify internal access

The server can use:

```csharp
Student student = new Student();
```

because the server has both:

1. A project reference to `StudentDatabaseDLL`.
2. Friend access through `InternalsVisibleTo("StudentSystemServer")`.

The client cannot directly use `Student`, which is intentional.

# Troubleshooting

## CS0246: StudentDatabaseDLL could not be found

This is a missing reference or namespace mismatch, not an internal-access error.

1. Right-click `StudentSystemServer`.
2. Select **Add** > **Project Reference**.
3. Tick `StudentDatabaseDLL`.
4. Confirm it appears under the server's **References** node.
5. Confirm `Person.cs` and `Student.cs` use:

```csharp
namespace StudentDatabaseDLL
```

6. Confirm the server uses:

```csharp
using StudentDatabaseDLL;
```

7. Clean and rebuild the solution.

## Student is inaccessible due to its protection level

Confirm the library `AssemblyInfo.cs` has:

```csharp
using System.Runtime.CompilerServices;
[assembly: InternalsVisibleTo("StudentSystemServer")]
```

Confirm the server assembly name is exactly `StudentSystemServer`.

## DatabaseInterface is inaccessible

Keep it public:

```csharp
public interface DatabaseInterface
```

## Final checklist

- `StudentDatabaseDLL` is the library project, assembly, and namespace.
- `StudentSystemServer` is the server project, assembly, and namespace.
- `DesktopClient` is the client project and namespace.
- All projects target `.NET Framework 4.7.2`.
- `Person` and `Student` are internal.
- The library has `InternalsVisibleTo("StudentSystemServer")`.
- The server has a project reference to `StudentDatabaseDLL`.
- `StudentDatabaseDLL` appears under the server's **References** node.
- `DatabaseInterface` remains public.
- The server and client reference `System.ServiceModel`.
- The server starts before the client.
