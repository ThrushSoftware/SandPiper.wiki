SandPiper works by having the Header class which is used to create protocols that both the client and server sides are aware of. We recommend you create your own headers in a separate DLL that will be shared between both the client and server sides. You can declare a Header like this:

`Header messageHeader = new Header("MESSAGE_HEADER", typeof(string));`

After you have declared headers, you will need to add the code each header will call when it has been received by the client. This is called the Header's callback.

`private static void message_Received(object[] args)'
'{'
'    string message = ((Holder<string>)args[0]).Item;'
'    Console.WriteLine("Received a message of {0}", message);'
'}`