SandPiper works by having the Header class which is used to create protocols that both the client and server sides are aware of. We recommend you create your own headers in a separate DLL that will be shared between both the client and server sides. You can declare a Header like this:

C#`Header messageHeader = new Header("MESSAGE_HEADER", typeof(Holder<string>));`

After you have declared headers, you will need to add the code each header will call when it has been received by the client. This is called the Header's callback.

```C#
private static void message_Received(object[] args)
{
    string message = ((Holder<string>)args[0]).Item;
    Console.WriteLine("Received a message of {0}", message);
}
```

After creating your headers, it is now time to create your first NetworkMonitor.
```C#
TcpClient client = new TcpClient();
client.Connect(serverAddress, serverPort);
NetworkMonitor monitor = new NetworkMonitor(new ConnectionInfo(client));
```
Now, you must register the header and start the monitor. It will do this in a separate thread from your main application.
```C#
monitor.RegisterHeader(messageHeader);
monitor.Start();
```
To close it's connection, you simply need to write `monitor.Stop();`
And that's it for the client side!
