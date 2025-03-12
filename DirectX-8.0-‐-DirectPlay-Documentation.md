I joined the Internet Explorer 5 team in 2000, but my first project was working on the DirectX 8.0 documentation. The project was running behind schedule and the documentation had to be developed quickly. 

I worked closely with the DirectPlay team over six months to create all of the documentation. The audience for this content is Game Developers coding in C+++.

I apologize for the glyphs scattered throughout, this was originally published as a Word 2000 document then printed as HTML so there are some conversion issues. 

***


<html>
<body lang=EN-US link=blue vlink="#954F72" style='word-wrap:break-word'>

<div class=WordSection1>

# DirectPlay

<p class=MsoNormal style='margin-bottom:6.0pt'>The Microsoft<span
style='font-size:7.0pt'>� </span>DirectPlay<span style='font-size:7.0pt'>�</span>
application programming interface (API) is the component of Microsoft<span
style='font-size:7.0pt'> </span>DirectX<span style='font-size:7.0pt'>�</span>
that enables you to write network applications such as multiplayer games.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Like other components of
DirectX, DirectPlay can be used with C, C++, and Microsoft Visual Basic<span
style='font-size:7.0pt'>�</span>.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>For an overview of the
organization of the DirectPlay Help, see Roadmap.</p>

<h1 style='page-break-after:avoid'>Roadmap</h1>

<p class=MsoNormal style='margin-bottom:6.0pt'>Information on Microsoft<span
style='font-size:7.0pt'>�</span> DirectPlay<span style='font-size:7.0pt'>�</span>
is presented in the following sections. </p>

<p class=MsoNormal style='margin-bottom:6.0pt'>What's New in DirectPlay. New
features and functionality of this component in Microsoft DirectX<span
style='font-size:7.0pt'>�</span> 8. If you've used DirectPlay before, read this
section first because this technology has been completely redesigned since
DirectX 7.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Introduction to DirectPlay. An
overview of what DirectPlay is and what it can do for your application,
together with a first look at some key objects and the steps involved in
creating a network application. </p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Understanding DirectPlay. A
deeper look at the underlying mechanisms. This section won't teach you how to
implement a DirectPlay session, but it will help you understand the application
programming interface (API) when you get into the details. </p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Using DirectPlay. A guide to
using the API. You'll probably want to familiarize yourself with the table of
contents for this section and then refer to parts of it as you need specific
information. Use it in conjunction with the reference section.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>DirectPlay C++ Samples. A guide
to the C/C++ sample applications in the SDK.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[Visual Basic]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>DirectPlay Visual Basic Samples.
A guide to the Visual Basic sample applications in the SDK.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>DirectPlay C/C++ Reference.
Detailed information for the DirectPlay C++ API. </p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[Visual Basic]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>DirectPlay Visual Basic
Reference. Detailed information the DirectPlay Visual Basic API. </p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<h1 style='page-break-after:avoid'>What's New in DirectPlay</h1>

<p class=MsoNormal style='margin-bottom:6.0pt'>The networking component of
Microsoft<span style='font-size:7.0pt'>�</span> DirectX<span style='font-size:
7.0pt'>�</span> has undergone a major revision. Microsoft DirectPlay<span
style='font-size:7.0pt'>�</span> introduces a new set of interfaces that enable
games to have more direct access to the hardware, providing better performance.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>The following list describes
some of the new DirectPlay features.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<p class=Term1><b>Interfaces have been completely rewritten.</b></p>

<p class=Def1>The complexity of creating a networked application has been
dramatically simplified by separating the interfaces for creating peer-to-peer
and client/server sessions. The interfaces for creating DirectPlay transport
sessions, which are defined in the Dplay8.h header file, are now:</p>

<p class=Term2><b>IDirectPlay8Peer</b></p>

<p class=Def2>Provides methods for creating peer-to-peer sessions.</p>

<p class=Term2><b>IDirectPlay8Client</b></p>

<p class=Def2>Provides methods for creating the client-side portion of a
client/server application.</p>

<p class=Term2><b>IDirectPlay8Server</b></p>

<p class=Def2>Provides methods for creating the server-side portion of a
client/server application.</p>

<p class=Term1><b>Lobbying is now independent from the rest of DirectPlay.</b></p>

<p class=Def1>DirectPlay has removed the requirement that a lobby client work
only with a DirectPlay application. This will allow for either the lobby
service provider or the application to implement DirectPlay without concern for
the other. Lobby implementation is now separated into two simplified interfaces
that are defined in the Dplobby8.h header file. </p>

<p class=Term2><b>IDirectPlay8LobbyClient</b></p>

<p class=Def2>This interface is used to manage a lobby client and for
enumerating and launching lobby-aware applications.</p>

<p class=Term2><b>IDirectPlay8LobbiedApplication</b></p>

<p class=Def2>This interface is used to register a lobby launchable application
with the system so it can be lobby launched. It also is used to get the
connection information from the lobby to enable game launching without querying
the user.</p>

<p class=Term1><b>Voice transmission has been added.</b></p>

<p class=Def1>DirectPlay Voice provides a set of interfaces to add real-time
voice communication to an application. The following interfaces are defined in
the Dvoice.h header file.</p>

<p class=Term2><b>IDirectPlayVoiceClient</b></p>

<p class=Def2>Provides methods to create and manage clients in a DirectPlay
Voice session.</p>

<p class=Term2><b>IDirectPlayVoiceServer</b></p>

<p class=Def2>Provides methods to host and manage a DirectPlay Voice session.</p>

<p class=Term2><b>IDirectPlayVoiceTest</b></p>

<p class=Def2>Used to test DirectPlay Voice audio configurations.</p>

<p class=Term1><b>Addressing information has moved from GUID-based data to
URL-based data format.</b></p>

<p class=Def1>Previous versions of DirectPlay used binary chunks of data with
GUID addresses that were difficult to implement and that humans could not read.
In DirectX 8.0, DirectPlay introduces the representation of addresses in URL
format. A set of interfaces, defined in Dpaddr.h, is used to create and
manipulate the new addressing format.</p>

<p class=Term2><b>IDirectPlay8Address</b></p>

<p class=Def2>Provides generic addressing methods used to create and manipulate
DirectPlay addresses.</p>

<p class=Term2><b>IDirectPlay8AddressIP</b></p>

<p class=Def2>Provides IP provider-specific addressing services.</p>

<p class=Term1><b>Higher scalability and better memory management have been
added.</b></p>

<p class=Def1>Increases in consumer bandwidth have dramatically affected
network game design and implementation. Improved DirectPlay thread-pool
management makes it easier to for the developer to design scalable, more robust
applications that can support massive multiplayer online applications.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[Visual Basic]</p>

</div>

<p class=Term1><b>Objects have been completely rewritten.</b></p>

<p class=Def1>The complexity of creating a networked application has been
dramatically simplified by separating the objects used for creating
peer-to-peer and client/server sessions. The objects for creating DirectPlay
transport sessions are now</p>

<p class=Term2><b>DirectPlay8Peer</b></p>

<p class=Def2>Provides methods for creating peer-to-peer sessions.</p>

<p class=Term2><b>DirectPlay8Client</b></p>

<p class=Def2>Provides methods for creating the client-side portion of a
client/server application.</p>

<p class=Term2><b>DirectPlay8Server</b></p>

<p class=Def2>Provides methods for creating the server-side portion of a
client/server application.</p>

<p class=Term1><b>Lobbying is now independent from the rest of DirectPlay.</b></p>

<p class=Def1>DirectPlay has removed the requirement that a lobby client work
only with a DirectPlay application. This will allow for either the lobby
service provider or the application to implement DirectPlay without concern for
the other. Lobby implementation is now separated into two simplified objects.</p>

<p class=Term2><b>DirectPlay8LobbyClient</b></p>

<p class=Term2>This object is used to manage a lobby client and for enumerating
and launching lobby-aware applications.</p>

<p class=Term2><b>DirectPlay8LobbiedApplication</b></p>

<p class=Def2>This object is used to register a lobby launchable application
with the system so it can be lobby launched. It also is used to get the
connection information from the lobby to enable game launching without querying
the user.</p>

<p class=Term1><b>Voice transmission has been added.</b></p>

<p class=Def1>DirectPlay Voice provides a set of objects to add real-time voice
communication to an application. The following objects are defined in the
Dvoice.h header file.</p>

<p class=Term2><b>DirectPlayVoiceClient</b></p>

<p class=Def2>Provides methods to create and manage clients in a DirectPlay
Voice session.</p>

<p class=Term2><b>DirectPlayVoiceServer</b></p>

<p class=Def2>Provides methods to host and manage a DirectPlay Voice session.</p>

<p class=Term2><b>DirectPlayVoiceTest</b></p>

<p class=Def2>Used to test DirectPlay Voice audio configurations.</p>

<p class=Term1><b>Addressing information has moved from GUID-based data to
URL-based data format.</b></p>

<p class=Def1>Previous versions of DirectPlay used binary chunks of data with
GUID addresses that were difficult to implement and that humans could not read.
In DirectX 8.0, DirectPlay introduces the representation of addresses in URL
format. DirectPlay provides an object that is used to create and manipulate the
new addressing format.</p>

<p class=Term2><b>DirectPlay8Address</b></p>

<p class=Def2>Provides generic addressing methods used to create and manipulate
DirectPlay addresses.</p>

<p class=Term1><b>Higher scalability and better memory management have been
added.</b></p>

<p class=Def1>Increases in consumer bandwidth have dramatically affected
network game design and implementation. Improved DirectPlay thread-pool
management makes it easier to for the developer to design scalable, more robust
applications that can support massive multiplayer online applications.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<p class=Term1><b>Better support for Firewalls and Network Address Translators
has been added.</b></p>

<p class=Def1>Writing network games that traverse Network Address Translators
(NATs), Firewalls, and other Internet Connection Sharing (ICS) methods can be
difficult, particularly for non-guaranteed (UDP) traffic. Because DirectPlay
8.0 has been developed with these issues in mind, it will support NAT solutions
where possible. The DirectPlay 8 TCP/IP service provider uses a single,
developer-selectable UDP port for game data, making it possible to configure
firewalls and NATs appropriately. Additionally, DirectPlay makes use of UDP so
that, for client/server games, clients behind some NATs will be able to connect
to games without additional configuration.</p>

<h1 style='page-break-after:avoid'>Introduction To DirectPlay</h1>

<p class=MsoNormal style='margin-bottom:6.0pt'>The Microsoft<span
style='font-size:7.0pt'>�</span> DirectPlay<span style='font-size:7.0pt'>�</span>
API provides developers with the tools to develop multiplayer applications such
as games or chat clients. For simplicity, this documentation will refer to all
such applications as &quot;games&quot;. A multiplayer application has two basic
characteristics:</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Two or more individual users,
each with a game client on their computer.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Network links that enable the
users' computers to communicate with each other, perhaps through a centralized
server.</span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'>DirectPlay provides a layer that
largely isolates your application from the underlying network. For most
purposes, your application can simply use the DirectPlay API, and enable
DirectPlay to handle the details of network communication. DirectPlay provides
many features that simplify the process of implementing many aspects of a
multiplayer application, including:</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Creating and managing both
peer-to-peer and client/server sessions</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Managing users and groups within
a session</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Managing messaging between the
members of a session over different network links and varying network
conditions</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Enabling applications to
interact with lobbies</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Enabling users to communicate
with each other by voice</span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'>This documentation provides a
high-level overview of the capabilities of DirectPlay. Subsequent sections will
take you into the details of how to use DirectPlay in your multiplayer game.</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Creating and Managing Sessions</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� DirectPlay Network Communication</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Communicating with DirectPlay
Objects</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� DirectPlay Lobby Support</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� DirectPlay Voice Communication</span></p>

<h2 style='page-break-after:avoid'>Creating and Managing Sessions</h2>

<p class=MsoNormal style='margin-bottom:6.0pt'>A game <i>session</i> is an
instance of a particular multiplayer game. A session has two or more users
playing simultaneously, each with the same game client on his or her computer.
A <i>player</i> is an entity in the game itself, and is defined by the
particular game. Each user may have more than one <i>player</i> in a game.
However, the game application must manage these players itself, using separate
Microsoft<span style='font-size:7.0pt'>�</span> DirectPlay<span
style='font-size:7.0pt'>�</span> interfaces or objects for each player.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>The first step in creating a
session is to collect a group of users. There are two basic approaches:</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Many game sessions are arranged
by a <i>lobby</i> application running on a remote computer. This approach is
used by most Internet-based games.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� It is also possible to arrange
games by having the individual users' computers communicate with each other.
This approach is typically limited such situations as a group of potential
users that are all on the same LAN.</span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Once the session has been
arranged, the game is launched and gameplay begins. As the session proceeds,
players may be eliminated from the session, or new players added. The details
are up to the individual game.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>With a multiplayer game, each
user's UI can be synchronized with that of all the other users in the session.
Managing a multiplayer session thus requires a continual stream of messages to
and from each user. For example, every time a player moves, a message must be
sent to update that player's position on all the other game clients in the
session. The core of DirectPlay is that part of the API that supports efficient
and flexible messaging between all the computers in a session. </p>

<p class=MsoNormal style='margin-bottom:6.0pt'>There are two basic ways to
structure the messaging <i>topology</i> of a session: <i>peer-to-peer</i> and <i>client/server</i>.
Both topologies have their advantages and limitations, so you will need to
evaluate which is most appropriate for your game.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>This section discusses</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Peer-to-Peer Topology</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Client/Server Topology</span></p>

<p class=Leh>&nbsp;</p>

<h3 style='page-break-after:avoid'>Peer-to-Peer Topology</h3>

<p class=MsoNormal style='margin-bottom:6.0pt'>A peer-to-peer game consists of
the individual players' computers, connected by network links. Schematically,
the topology of a four-player peer-to-peer game looks like:</p>

<p class=Art><span style='font-family:"Times New Roman",serif'><img width=209
height=157 id="Picture 6" src="dplay_files/image001.gif"></span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Gameplay is handled by having
each user's game client communicate directly with the other users' clients. For
instance, when one user moves, the game client must send three update messages,
one to each of the other users' computers.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>A peer-to-peer game is normally
arranged and launched through a <i>lobby client</i> application that resides on
the user's computer. There are two basic ways the lobby client can arrange a
session:</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� The lobby client communicates
directly with other potential users' lobby clients. This approach can be used,
for instance, to arrange a game among users on the same LAN subnet.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� The lobby client acts as a link
to lobby server application running on a remote computer. This is the way
Internet-based games are normally arranged.</span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Once a session has been arranged
and launched, most or all of the messaging will be user to user. If a lobby
server is involved, it will only be handling such tasks as updating its list of
session members when a player leaves the game, or enabling a new user to
request entry to the session. Otherwise, the server stays in the background,
and is typically not even aware of most of the messages that are being sent.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Because the server is either
non-existent or at least not directly involved with the game play, one user is
designated as the game <i>host</i>. They are responsible for handling
logistical details such as bringing new players into an ongoing session.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Peer-to-peer games have the
advantage of simplicity. All that is needed is a collection of players with
game clients, and a way to organize a session. The primary drawback of the
peer-to-peer topology is scalability. As the number of users increase, the number
of messages needed to facilitate game play increases geometrically. The maximum
number of users that can be accommodated depends on the game and the network
bandwidth, but is typically no more than 20-30.</p>

<h3 style='page-break-after:avoid'>Client/Server Topology</h3>

<p class=MsoNormal style='margin-bottom:6.0pt'>A client/server game consists of
the individual players' computers, connected to a central server computer.
Schematically, the topology of a four-player peer-to-peer game looks like:</p>

<p class=Art><span style='font-family:"Times New Roman",serif'><img width=220
height=154 id="Picture 5" src="dplay_files/image002.gif"></span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Gameplay is handled by having
each user's game client communicate with the server. The server is responsible
for passing information on to the other users. For instance, when one user
moves, they send a message to the server. The server then sends messages to the
other players to inform them of a change in game state. The server can have a
number of responsibilities:</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Act as the session's messaging
hub. Each computer only needs to send messages to the server. The server
handles the logistics of synchronizing all the other users. This arrangement
can substantially reduce message traffic, especially for large games.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Host the game. The server
normally takes care of the tasks that must be handled by the session host in a
peer-to-peer game.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Support many aspects of the
game. The server often does much more than support game logistics. With many
games, especially large ones, much of the processing that maintains the
&quot;game universe&quot; takes place on the server. The game clients are primarily
responsible for handling the user's UI.</span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'>A client/server game is normally
arranged and launched through a <i>lobby client</i> application that resides on
the user's computer. The lobby client acts as a link to a lobby server
application that is normally running on a the same remote computer that is
hosting the game. Once the game has been launched, the game server application becomes
the host, and handles tasks such as admitting new users to the game.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>There are a number of advantages
to client/server games:</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� They are more efficient,
especially for large-scale games. In particular, the scale much better than
peer-to-peer games, because additional players only cause a linear increase in
the messaging traffic. The client/server topology is necessary for massively-multiplayer
games. </span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� You not limited by the
processing power of your users' computers. You can locate much of the
processing required to maintain a large complex &quot;game universe&quot; on a
single powerful computer, and let the users' computers handle the UI.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� You can control key aspects of
your game at a central site. For instance, you can often update the game or fix
bugs by simply modifying the server application, avoiding the need to update
large numbers of game clients.</span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'>However, once you have developed
and shipped a peer-to-peer game, you are essentially finished. The game clients
are largely self-sufficient. With a client/server game, you have an ongoing
commitment to your users that goes beyond providing normal support services.
You must also provide and maintain a game server computer and the associated
software, along with the network links to handle all the messaging, for the
lifetime of the application. In the case of massively multiplayer games, you
may need to operate your servers for extended periods with few or no breaks in
service, or risk angering users by disrupting their gameplay.</p>

<h2 style='page-break-after:avoid'>DirectPlay Network Communication</h2>

<p class=MsoNormal style='margin-bottom:6.0pt'>The primary function of
Microsoft<span style='font-size:7.0pt'>�</span> DirectPlay<span
style='font-size:7.0pt'>�</span> is to provide you with efficient and flexible
messaging support that largely isolates your application from the underlying
network hardware and software. If you need to send a status update, you can
simply call the relevant DirectPlay API, regardless of what kind of network
link is involved. DirectPlay network service providers support communication
over TCP/IP, IPX, modem, and serial links.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>This section discusses.</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� DirectPlay Transport Protocol</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� DirectPlay Addresses</span></p>

<p class=Leh>&nbsp;</p>

<h4 style='page-break-after:avoid'>Notes</h4>

<p class=MsoNormal style='margin-bottom:6.0pt'>DirectPlay does not support
secure communications.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>To use modems on Microsoft
Windows<span style='font-size:7.0pt'>�</span> 95 systems, you must install
version 2.0 of the Telephony API (TAPI). You can download TAPI 2.0 from
http://www.microsoft.com.</p>

<h3 style='page-break-after:avoid'>DirectPlay Transport Protocol</h3>

<p class=MsoNormal style='margin-bottom:6.0pt'>The core of the Microsoft<span
style='font-size:7.0pt'>�</span> DirectPlay<span style='font-size:7.0pt'>�</span>
networking capabilities is the DirectPlay protocol. This transport-layer
protocol has been completely overhauled for DirectPlay 8, and is now used for
all messaging. The DirectPlay protocol is focused on making it simple for you
to send data from the sending application to the target application, without
needing to worry about what happens in between. The protocol offers a number of
features that are tailored to the needs of multiplayer games, including:</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Reliable and unreliable delivery
of messages. Reliable messages will be resent until the target application
receives them. You can assign the delivery type on a message-by-message basis.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Sequential and non-sequential
delivery of messages. Sequential messages will be passed to the target
application in the order they were sent.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Message fragmentation and
reassembly. If message size exceeds the capacity of a particular network,
DirectPlay automatically fragments and reassembles the message.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Congestion control. DirectPlay
automatically <i>throttles</i> your outgoing messages to a level that can be
handled by the target. This feature prevents you from flooding the target with
more messages than it can process.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Send prioritization. To ensure
that the most important messages get sent first, DirectPlay enables you to
designate messages as low, medium, or high priority. The high priority messages
are sent to the front of the output queue, followed by medium and low priority
messages.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Message timeouts. To prevent the
outgoing message queue from being clogged with messages that have been
superseded by more recent messages, DirectPlay enables you to assign a timeout
value to all messages. When a message times out, it is removed from the
outgoing message queue, regardless of whether it has been sent or not.</span></p>

<h3 style='page-break-after:avoid'>DirectPlay Addresses</h3>

<p class=MsoNormal style='margin-bottom:6.0pt'>In order to deliver messages,
each participant in a multiplayer game must have a unique address. Addresses
can refer either to the computer that your application is running on (<i>device
address</i>), or a computer that your application needs to communicate with (<i>host
address</i>).</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Microsoft<span style='font-size:
7.0pt'>�</span> DirectPlay<span style='font-size:7.0pt'>�</span> addresses are
in the form of URL strings. These strings consist of a scheme, scheme
separator, and data string in the following general format.</p>

<p class=Ex>x-directplay:/[<i>data string</i>]</p>

<p class=Ex>&nbsp;</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>The data string contains several
elements that specify everything that is needed to enable communication to take
place between sender and target, over a variety of different types of network
link.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>In use, the URL strings are
embedded in a DirectPlay address object which is passed to or from DirectPlay
API methods. You have the option of either manipulating the URL string
directly, or using the methods exposed by the address object to handle each element
of the data string separately.</p>

<h2 style='page-break-after:avoid'>Communicating with DirectPlay Objects</h2>

<p class=MsoNormal style='margin-bottom:6.0pt'>Microsoft<span style='font-size:
7.0pt'>�</span> DirectPlay<span style='font-size:7.0pt'>�</span> essentially
consists of a collection of COM objects. Each object exposes one or more
interfaces that enable you to control various aspects of DirectPlay. For
instance, the DirectPlay peer object (CLSID_DirectPlay8Peer) is used to manage
peer-to-peer games.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>You communicate with a
DirectPlay object by calling the methods exposed by its interfaces. For
instance, to send some data to another user in a peer-to-peer game, you would
send a message by calling the <b>IDirectPlay8Peer::SendTo</b> method.
DirectPlay then takes care of getting the message to its target.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[Visual Basic]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>You communicate with a
DirectPlay object by calling the methods exposed by its interfaces. For
instance, to send some data to another user in a peer-to-peer game, you would
send a message by calling the <b>DirectPlay8Peer.SendTo</b> method. DirectPlay
then takes care of getting the message to its target.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>DirectPlay communicates with
your application through one or more <i>callback functions</i>. These functions
are similar in principle to the familiar Window procedure. Your application
implements the callback function and passes a pointer to the function to
DirectPlay during initialization. When DirectPlay needs to communicate with
your application, it calls the callback function and passes in two key items of
information:</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� A message ID that identifies the
message type</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� A pointer to a block of data,
typically a structure, that provides any needed details.</span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'>For instance, when the message
sent in the above example arrives at its target, the target application's
callback function will receive a message with a DPNMSGID_RECEIVE message id,
indicating that a message has arrived from another user. The accompanying
structure contains the data.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Because much of DirectPlay
messaging is multithreaded, it is critical that callback functions be properly
implemented.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[Visual Basic]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>DirectPlay communicates with
your application through one or more <i>message handlers</i>. A message handler
is an object that DirectPlay calls to notify your application of various
events. The documentation describes the methods that are exposed by the object,
but you must implement all of the objects methods in your application. You then
register the object during startup, and DirectPlay will call the object's
methods to notify you when an event has occurred. Additional information about
the event is passed through the method's parameters. </p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<h2 style='page-break-after:avoid'>DirectPlay Lobby Support</h2>

<p class=MsoNormal style='margin-bottom:6.0pt'>A lobby is an application whose
primary purpose is to enable players to meet and arrange games. It is typically
located on a remote computer, and accessed over the Internet. Lobby servers
often also perform a variety of other functions, such as hosting chat rooms,
posting news and information, and selling merchandise. While lobby servers are
convenient and commonly used to arrange multiplayer games, they aren't
required. Multiplayer games can also be arranged by direct communication
between lobby clients.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>There are normally three
components that are needed to enable a game to interact with a lobby:</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� A <i>lobby server</i></span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� A<i> lobby client</i></span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� A <i>lobbyable</i> game.</span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Microsoft<span style='font-size:
7.0pt'>�</span> DirectPlay<span style='font-size:7.0pt'>�</span> does not
specify how you should implement a lobby server application. Instead,
DirectPlay provides support for a lobby client. A lobby client is an
application that is implemented by a lobby server vendor, and installed on each
user's system. It serves as a link between the user and the lobby. While you
could handle such communication directly, you would have to know the specific
implementation details of every lobby that might launch your game. </p>

<p class=MsoNormal style='margin-bottom:6.0pt'>The lobby client application
handles the details of communicating with its associated lobby server, using
whatever protocols are appropriate. The lobby client communicates with the user
and their game applications through a DirectPlay interface. DirectPlay then
passes messages to the application. The application can also use a DirectPlay
interface to pass messages to the lobby client.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>A lobby can launch virtually any
application. However, the application must have some specific lobby-aware
components to take full advantage of lobby-launching. In particular, a
lobbyable application can communicate with the lobby client throughout the course
of the session. If an application is registered as lobbyable, the lobby client
also automatically receives updates for various changes in game status, such as
host migration.</p>

<h2 style='page-break-after:avoid'>DirectPlay Voice Communication</h2>

<p class=MsoNormal style='margin-bottom:6.0pt'>The current trend toward
team-based multiplayer games makes player-to-player communication an essential
part of gameplay. Historically this has been confined to text-based
communication, where players type out the messages to their teammates. Although
suitable for slower, turn-based games, text-based communication is at best an
inconvenience for real-time games. Not only does it put slow typists at a
disadvantage during gameplay but also it is a significant break in the reality
that games attempt to create for the player. An obvious solution to the problem
is the use of speech as a means for communication. It requires no training and
increases the immersion of the game itself. </p>

<p class=MsoNormal style='margin-bottom:6.0pt'>The windows platform provides
all the tools required to provide real-time voice conferencing to video game
developers, but it requires a significant amount of effort on the part of the
game developer. This, combined with the cost and difficulty of obtaining the
rights to compression technology capable of handling extremely low bandwidth
situations, has prevented the wide-spread use of voice in games. </p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Microsoft<span style='font-size:
7.0pt'>�</span> DirectPlay<span style='font-size:7.0pt'>�</span> 8.0 provides
the game developer with a robust real-time voice conferencing system that
requires a minimal amount of effort to use.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>&nbsp;</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>&nbsp;</p>

<h1 style='page-break-after:avoid'>Understanding DirectPlay</h1>

<p class=MsoNormal style='margin-bottom:6.0pt'>This section of the Microsoft<span
style='font-size:7.0pt'>� </span>DirectPlay<span style='font-size:7.0pt'>�</span>
documentation provides the basic background you need to understand how to use
the DirectPlay API in your application.</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� <span style='position:relative;
top:-.5pt'>Peer-to-Peer Sessions</span></span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Client/Server Sessions</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� DirectPlay Lobbies</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Basic Networking</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� DirectPlay Callback Functions
and Multithreading Issues</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Understanding DirectPlay Voice</span></p>

<h2 style='page-break-after:avoid'>Peer-to-Peer Sessions</h2>

<p class=MsoNormal style='margin-bottom:6.0pt'>A peer-to-peer session consists
of a collection of users connected by a network. While a lobby server may be
used to arrange and launch the game, the messaging needed to run the game is
sent directly from one user's to another. Any communication with the lobby
server is for such limited purposes as updating the list of participants.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>With a peer-to-peer game,
everything that is needed to run the game is part of the client software. With
no server involved, all the processing needed to create and maintain the game
universe must be handled by the client applications. This document discusses
the basic principles of a lobbyable Microsoft<span style='font-size:7.0pt'>� </span>DirectPlay<span
style='font-size:7.0pt'>�</span> peer-to-peer game. For a simple working
example of a peer-to-peer application, see the SimplePeer application included
with the SDK.</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Initiating a Peer-to-Peer
Session</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Selecting a Service Provider for
a Peer-to-Peer Session</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Selecting a Host for a
Peer-to-Peer Session</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Connecting to a Peer-to-Peer
Session</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Managing a Peer-to-Peer Session</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Host Migration</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Normal Peer-to-Peer Game Play</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Leaving a Peer-to-Peer Session</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Terminating a Peer-to-Peer
Session</span></p>

<h3 style='page-break-after:avoid'>Initiating a Peer-to-Peer Session</h3>

<p class=MsoNormal style='margin-bottom:6.0pt'>A peer-to-peer game can be
launched directly by the user, or <i>lobby-launched</i> by a <i>lobby client</i>
application that resides on the user's computer. This documentation will assume
that the game is lobbyable, and can communicate with the lobby client. </p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>One of the first steps you
should take is to determine whether your game was lobby-launched. To do so,
create and initialize a lobbied application object (CLSID_DirectPlay8LobbiedApplication).
When you do so, you pass the object a pointer to your lobbied application
message handler. This message handler receives messages directly from the
lobbied application object, and indirectly from the lobby client and the lobby.</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� If the application was
lobby-launched, the <b>IDirectPlay8LobbiedApplication::Initialize</b> method
returns a connection handle for the lobby client and a <b>DPL_MSGID_CONNECT</b>
message is sent to your lobbied application message handler. The <b>pdplConnectionSettings</b>
member of the associated structure points to a <b>DPL_CONNECTION_SETTINGS </b>structure
that contains connection information such as address objects for the members of
the session.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� If the application was not lobby
launched, you will receive neither the connection handle, nor the message.
However, if you call <b>IDirectPlay8LobbiedApplication::SetAppAvailable</b>, a
lobby client can later connect your running application to a session by sending
your lobbied application message handler a <b>DPL_MSGID_CONNECT</b> message.</span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'>You should also create and
initialize a peer object (CLSID_DirectPlay8Peer). This object will be your
primary means of communicating with Microsoft<span style='font-size:7.0pt'>� </span>DirectPlay<span
style='font-size:7.0pt'>�</span>, and the other users in the session. If you
want to have multiple players in the session, you must create a separate
instance of this object for each player.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[Visual Basic]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>One of the first steps you
should take is to determine whether your game was lobby-launched. To do so,
create a <b>DirectPlay8LobbiedApplication</b> object and a <b>DirectPlay8LobbyEvent
</b>object. Register the <b>DirectPlay8LobbyEvent</b> object with Microsoft<span
style='font-size:7.0pt'>� </span>DirectPlay<span style='font-size:7.0pt'>�</span>
by calling <b>DirectPlay8LobbiedApplication.RegisterMessageHandler</b>. The <b>DirectPlay8LobbyEvent</b>
object is essentially an event handler that receives notifications directly
from the lobbied application object, and indirectly from the lobby client and
the lobby. It is not provided by DirectPlay and must be implemented by your
application. See the reference documentation for details.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>If the application was
lobby-launched, DirectPlay will call your <b>DirectPlay8LobbyEvent.Connect</b>
method. The <i>dlNotify</i> parameter will contain a <b>DPL_MESSAGE_CONNECT</b>
type with connection information. such as address objects for the members of
the session.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>You should also create a <b>DirectPlay8Peer</b>
object and register a <b>DirectPlay8Event</b> notification handler object by
calling <b>DirectPlay8Peer.RegisterMessageHandler</b>. These objects will be
your primary means of communicating with DirectPlay and the other users in the
session. If you want to have multiple players in the session, you must create a
separate instance of these objects for each player.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<h3 style='page-break-after:avoid'>Selecting a Service Provider for a
Peer-to-Peer Session</h3>

<p class=MsoNormal style='margin-bottom:6.0pt'>The service provider is your
network connection. Most games use either the TCP/IP or modem service provider,
but Microsoft<span style='font-size:7.0pt'>� </span>DirectPlay<span
style='font-size:7.0pt'>�</span> also provides support for serial and IPX
connections. </p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>If your user was connected to
the session by a lobby client, you can determine the appropriate service
provider by examining the <b>DPL_CONNECTION_SETTINGS </b>structure that
accompanies the <b>DPL_MSGID_CONNECT</b> message. Otherwise, you may need to
determine which service provider to use, perhaps by querying the user. You can
use the peer object's <b>IDirectPlay8Peer::EnumServiceProviders</b> method to
enumerate the available service providers. See Using DirectPlay Enumerations
for further discussion.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[Visual Basic]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>If your user was connected to
the session by a lobby client, you can determine the appropriate service
provider by examining the <b>DPL_MESSAGE_CONNECT </b>structure that accompanies
the <b>DirectPlay8LobbyEvent.Connect</b> method. Otherwise, you may need to
determine which service provider to use, perhaps by querying the user. You can
also use the peer object's <b>DirectPlay8Peer.GetServiceProvider</b> enumerate
the available service providers.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>Once you have selected a service
provider, you can then create a DirectPlay address object for your user (a <i>device
address)</i>. You will use this address to identify your device with a number
of DirectPlay methods. See DirectPlay Addressing for a detailed discussion of
DirectPlay addresses and address objects.</p>

<h3 style='page-break-after:avoid'>Selecting a Host for a Peer-to-Peer Session</h3>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>Although most aspects of
peer-to-peer games can be handled by the various users' communicating directly
with each other, there are some tasks that must have a single owner. These
tasks are handled by the game host. To join a session, you must know the address
of the session's host. A common way to select a host is through a lobby server.
In that case, when a user's application is connected to the session, the
connection settings that you receive with the <b>DPL_MSGID_CONNECT</b> message
include the host's address object. To find out who the session host is:</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Check the <b>dwFlags</b> member
of the <b>DPL_CONNECTION_SETTINGS </b>structure that is returned. If that
member is set to DPLCONNECTSETTINGS_HOST, your system is the host.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� If the DPLCONNECTSETTINGS_HOST
flag is not set, then you can get the address of the host from the <b>pdp8HostAddress</b>
member.</span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'>You can also create a broadcast
session, perhaps on a LAN subnet, by advertising yourself as a session host. To
do so call <b>IDirectPlay8Peer::SetPeerInfo </b>to set the player's name and
then call <b>IDirectPlay8Peer::Host</b> to advertise yourself as a potential
host. You specify the configuration of the game by assigning values the <b>DPN_APPLICATION_DESC</b>
structure that is passed through the <i>pdnAppDesc</i> parameter of <b>IDirectPlay8Peer::Host</b>.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>To allow your user to examine
the available sessions and hosts, you can enumerate the available hosts by
calling <b>IDirectPlay8Peer::EnumHosts</b>. Once the user has selected a
session, you can request a connection.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[Visual Basic]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>Although most aspects of
peer-to-peer games can be handled by the various users' communicating directly
with each other, there are some tasks that must have a single owner. These
tasks are handled by the game host. To join a session, you must know the
address of the session's host. A common way to select a host is through a lobby
server. In that case, when a user's application is connected to the session,
the connection settings that you receive when Microsoft<span style='font-size:
7.0pt'>� </span>DirectPlay<span style='font-size:7.0pt'>�</span> calls your <b>DirectPlay8LobbyEvent.Connect</b>
method include the host's address object. To find out who the session host is:</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Check the <b>dwFlags</b> member
of the <b>DPL_CONNECTION_SETTINGS </b>structure that is contained in the <b>DPL_MESSAGE_CONNECTION_SETTINGS
</b>passed as the <i>dlNotify</i> parameter. If that member is set to
DPLCONNECTSETTINGS_HOST, your system is the host.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� If the DPLCONNECTSETTINGS_HOST
flag is not set, then you can get the address of the host from the <b>pdp8HostAddress</b>
member.</span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'>You can also create a broadcast
session, perhaps on a LAN subnet, by advertising yourself as a session host. To
do so call <b>DirectPlay8Peer.SetPeerInfo </b>to set the player's name and then
call <b>DirectPlay8Peer.Host</b> to advertise yourself as a potential host. You
specify the configuration of the game by assigning values the <b>DPN_APPLICATION_DESC</b>
type that is passed through the <i>pdnAppDesc</i> parameter of <b>IDirectPlay8Peer.Host</b>.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>To allow your user to examine
the available sessions and hosts, you can enumerate the available hosts by
calling <b>DirectPlay8Peer.EnumHosts</b>. Once the user has selected a session,
you can request a connection.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<h3 style='page-break-after:avoid'>Connecting to a Peer-to-Peer Session</h3>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>Unless you are the session host,
you will need to connect your player to the session. To do so, you must have
the address of the session host. If your application was connected by a lobby
client, you can obtain the host's address by calling <b>IDirectPlay8LobbiedApplication::GetConnectionSettings</b>.
You can also obtain the address by enumerating the available hosts. The
information returned by the enumeration includes each host's addresses, and a <b>DPN_APPLICATION_DESC</b>
structure that describes the associated session.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>To ask to join a session, call <b>IDirectPlay8Peer::SetPeerInfo</b>
to set your player's name, and then call <b>IDirectPlay8Peer::Connect</b> with
the selected host's address to connect to the session.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>When a player attempts to join a
session, the host receives a <b>DPN_MSGID_INDICATE_CONNECT</b> message. To
accept the player into the session, return S_OK. Returning any other value
rejects the request. In either case, the player will receive a <b>DPN_MSGID_CONNECT_COMPLETE</b>
message that contains your response. If the host accepted the connection, the <b>hResultCode</b>
member of the associated structure will be set to S_OK. If not, <b>hResultCode</b>
will be set to DPNERR_HOSTREJECTEDCONNECTION.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>The host can define a player
context value when they receive the <b>DPN_MSGID_INDICATE_CONNECT </b>message,
however the player ID will not yet be defined. The host can also wait to define
a player context value until they receive a <b>DPN_MSGID_CREATE_PLAYER</b>
message, which includes the player ID. Ordinary players to not receive a <b>DPN_MSGID_INDICATE_CONNECT
</b>message.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Once the new player is
connected, each member of the session, including the host, receives a <b>DPN_MSGID_CREATE_PLAYER</b>
message announcing the new player. The structure associated with the message
contains the player ID that you will use to send messages to that player. Peers
that are not hosts must define the player context value when they handle this
message. Once a peer or host has returned from handling this message, that
player context value is set for the session, and cannot be changed. See Using
Player Context Values for more discussion of player context values.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[Visual Basic]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>Unless you are the session host,
you will need to connect your player to the session. To do so, you must have
the address of the session host. If your application was connected by a lobby
client, you can obtain the host's address by calling <b>DirectPlay8LobbiedApplication.GetConnectionSettings</b>.
You can also obtain the address by enumerating the available hosts. The
information returned by the enumeration includes each host's addresses, and a <b>DPN_APPLICATION_DESC</b>
structure that describes the associated session.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>To ask to join a session, call <b>DirectPlay8Peer.SetPeerInfo</b>
to set your player's name, and then call <b>DirectPlay8Peer.Connect</b> with
the selected host's address to connect to the session.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>When a player attempts to join a
session, the Microsoft<span style='font-size:7.0pt'>� </span>DirectPlay<span
style='font-size:7.0pt'>�</span> calls the host's <b>DirectPlay8Event.IndicateConnect</b>
method. To accept the player into the session, set the method's <i>fRejectMsg</i>
parameter to False before returning. Setting <i>fRejectMsg</i> to True rejects
the request. In either case, the player's <b>DirectPlay8Event.ConnectComplete</b>
method will be called with the response. If the host accepted the connection,
the <b>hResultCode </b>member<b> </b>of the <b>DPNMSG_CONNECT_COMPLETE</b> type
will be set to 0. If the request was rejected or failed for some other reason, <b>hResultCode</b>
will be set to an error code.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Once the new player is
connected, DirectPlay announces the new player by calling <b>DirectPlay8Event.CreatePlayer</b>
for each member of the session, including the host. The <i>lPlayerID</i>
parameter contains the player ID that you will use to send messages to that
player.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<h3 style='page-break-after:avoid'>Managing a Peer-to-Peer Session</h3>

<p class=MsoNormal style='margin-bottom:6.0pt'>The session host is responsible
for managing the session, including:</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Managing the list of session
members and their network addresses</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Deciding whether a new user is
allowed to join the session.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Notifying all members when a new
user joins the session, and passing them the new user's address.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Providing new users with the
current game state</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Notifying all users when a user
leaves the session</span></p>

<p class=Le>&nbsp;</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>When players attempt to join a
session, the host will receive a <b>DPN_MSGID_INDICATE_CONNECT</b> message. To
accept the player into the session return S_OK. Returning any other value
rejects the request. In either case, the player will receive a <b>DPN_MSGID_CONNECT_COMPLETE</b>
message that contains your response.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>The host can remove a player
from the session by calling <b>IDirectPlay8Peer::DestroyPeer</b>. Other members
of the session cannot call this method successfully. If you want to allow
players to request that another player be removed from the session, you must
send the request to the host with normal Microsoft<span style='font-size:7.0pt'>�
</span>DirectPlay<span style='font-size:7.0pt'>�</span> messaging, and have the
host handle the request.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[Visual Basic]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>When players attempt to join a
session, Microsoft<span style='font-size:7.0pt'>� </span>DirectPlay<span
style='font-size:7.0pt'>�</span> will call the host's <b>DirectPlay8Event.IndicateConnect</b>
method. To accept the player into the session set <i>fRejectMsg</i> to False.
Setting <i>fRejectMsg</i> to any other value rejects the request. In either
case, DirectPlay calls the player's <b>DirectPlay8Event.ConnectComplete</b>
method with the response to the request.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>The host can remove a player
from the session by calling <b>DirectPlay8Peer.DestroyPeer</b>. Other members
of the session cannot call this method successfully. If you want to allow
players to request that another player be removed from the session, you must
send the request to the host, and have the host handle the request.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<h3 style='page-break-after:avoid'>Host Migration</h3>

<p class=MsoNormal style='margin-bottom:6.0pt'>While the host must be one of
the initial members of the session, they may choose to leave before session is
finished. When the host leaves the session, there are two possible outcomes :</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� The session terminates.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� The host <i>migrates</i>, and
another user becomes host.</span></p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>Sessions may or may not permit
host migration. To enable host migration, the session organizer must set the
DPNSESSION_MIGRATE_HOST flag in the <b>dwFlags</b> member of the <b>DPN_APPLICATION_DESC
</b>structure when they set up the game. If this flag is not set, the session
terminates when the host leaves.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>If the DPNSESSION_MIGRATE_HOST
flag is set, the host can still force the session to terminate by calling <b>IDirectPlay8Peer::TerminateSession</b>.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>If DPNSESSION_MIGRATE_HOST flag
is set and the host leaves the session, Microsoft<span style='font-size:7.0pt'>�
</span>DirectPlay<span style='font-size:7.0pt'>�</span> will select a new
session host. All remaining session members will receive a <b>DPN_MSGID_HOST_MIGRATE</b>
message that includes the ID of the new host.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[Visual Basic]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>Sessions may or may not permit
host migration. To enable host migration, the session organizer must set the
DPNSESSION_MIGRATE_HOST flag in the <b>dwFlags</b> member of the <b>DPN_APPLICATION_DESC
</b>type when they set up the game. If this flag is not set, the session
terminates when the host leaves or loses their connection.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>If the DPNSESSION_MIGRATE_HOST
flag is set, the host can still force the session to terminate by calling <b>DirectPlay8Peer.TerminateSession</b>.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>If DPNSESSION_MIGRATE_HOST flag
is set and the host leaves the session, Microsoft<span style='font-size:7.0pt'>�
</span>DirectPlay<span style='font-size:7.0pt'>�</span> will select a new
session host. DirectPlay will call the <b>DirectPlay8Event.HostMigrate</b>
method of all remaining session members with the ID of the new host.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<h3 style='page-break-after:avoid'>Normal Peer-to-Peer Game Play</h3>

<p class=MsoNormal style='margin-bottom:6.0pt'>In Microsoft<span
style='font-size:7.0pt'>� </span>DirectPlay<span style='font-size:7.0pt'>�</span>,
a message is essentially a block of game-related data that you send to one or
more members of the session. DirectPlay does not specify the contents or format
of the data block, it just provides a mechanism to transmit the data from one
user to another. Once the game is underway, each session member will normally
send a constant stream of messages to all other members of the session for the
duration of the game. The primary purpose of these messages is to keep the game
state synchronized, so that each user's application displays the same UI.
However, messages can also be used for a variety of other game-specific
purposes.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>For many games, especially
rapidly changing ones, you may have to manage your messaging carefully.
DirectPlay throttles outgoing messages to a level that can be handled by the
target. You will have be careful that you do not send messages too rapidly, and
ensure that the most important messages get through. See Basic Networking for a
discussion of how to effectively handle DirectPlay messaging.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>To send a message to another
session member, call <b>IDirectPlay8Peer::SendTo</b>. That member will receive
a <b>DPN_MSGID_RECEIVE </b>message with the data. To send a message to a
specific player, set the <i>dpnid</i> parameter to the player ID that you
received with the associated <b>DPN_MSGID_CREATE_PLAYER</b> message. You can
also send a message to every player in the session by setting <i>dpnid</i> to
DPNID_ALL_PLAYERS_GROUP. You can also define groups of players, and use a
single <b>SendTo </b>call to send a message to all members of a group.</p>

<p class=Ns><span style='font-family:"Times New Roman",serif'>&nbsp;</span></p>

<p class=Nh>Note</p>

<p class=Np1>You can also use the <b>IDirectPlay8Peer::SetPeerInfo</b> method
to send information to other users. They will receive the information with a <b>DPN_MSGID_PEER_INFO</b>
message. However, this way of transmitting information is not very efficient,
and should not be used for normal messaging.</p>

<p class=Ne>&nbsp;</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[Visual Basic]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>To send a message to another
session member, call <b>DirectPlay8Peer.SendTo</b>. DirectPlay will call that
members <b>DirectPlay8Event.Receive</b> method with the data. To send a message
to a specific player, set the <i>idSend</i> parameter to the player ID that you
when your <b>DirectPlay8Event.CreatePlayer</b> method was called. You can also
send a message to every player in the session by setting <i>idSend</i> to
DPNID_ALL_PLAYERS_GROUP. You can also define groups of players, and use a
single <b>SendTo </b>call to send a message to all members of a group.</p>

<p class=Ns><span style='font-family:"Times New Roman",serif'>&nbsp;</span></p>

<p class=Nh>Note</p>

<p class=Np1>You can also use the <b>DirectPlay8Peer.SetPeerInfo</b> method to
send information to other users. DirectPlay will call their <b>DirectPlay8Event.InfoNotify</b>
method with the information. However, this way of transmitting information is
not very efficient, and should not be used for normal messaging.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<h4 style='page-break-after:avoid'>Using Groups</h4>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>Many games allow players to be
organized into groups. For instance, strategy games typically allow individual
players to be organized into groups that can then be directed as a single
entity. Microsoft<span style='font-size:7.0pt'>� </span>DirectPlay<span
style='font-size:7.0pt'>�</span> also allows the formation of groups of
players. DirectPlay groups are essentially a way to simplify your messaging.
Once you have defined a group, you can send a message to every group member
with a single call to <b>IDirectPlay8Peer::SendTo</b>. While DirectPlay groups
normally correspond to the groups that are defined by the game, you are free to
create a group for any reason.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>To create a DirectPlay group,
call <b>IDirectPlay8Peer::CreateGroup</b> All session members will then receive
a <b>DPN_MSGID_CREATE_GROUP</b> message with the details. The message will
include a group ID that is used to send messages to the group.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Once the group is created, you
then add players by calling <b>IDirectPlay8Peer::AddPlayerToGroup</b>. Session
members will then receive a <b>DPN_MSGID_ADD_PLAYER_TO_GROUP</b> message with
the IDs of the group and the player that was just added.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Once the group is established,
you can send data to the group by calling <b>IDirectPlay8Peer::SendTo</b>, with
the <i>dpnid</i> parameter set to the group ID. All group members will then
receive a <b>DPN_MSGID_RECEIVE</b> message with the data. </p>

<p class=MsoNormal style='margin-bottom:6.0pt'>To remove a player from a group,
call <b>IDirectPlay8Peer::RemovePlayerFromGroup</b>. The session members will
receive a <b>DPN_MSGID_DESTROY_PLAYER </b>message with the player's ID.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Finally, when you no longer need
the group, you can destroy it by calling <b>IDirectPlay8Peer::DestroyGroup</b>
All session members will then receive a <b>DPN_MSGID_DESTROY_GROUP</b> message
with the group ID.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[Visual Basic]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>Many games allow players to be
organized into groups. For instance, strategy games typically allow individual
players to be organized into groups that can then be directed as a single
entity. Microsoft<span style='font-size:7.0pt'>� </span>DirectPlay<span
style='font-size:7.0pt'>�</span> also allows the formation of groups of
players. DirectPlay groups are essentially a way to simplify your messaging.
Once you have defined a group, you can send a message to every group member
with a single <b>DirectPlay8Peer.SendTo. </b>While DirectPlay groups normally
correspond to the groups that are defined by the game, you are free to create a
group for any reason.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>To create a DirectPlay group,
call <b>DirectPlay8Peer.CreateGroup</b>. DirectPlay will call all session
members' <b>DirectPlay8Event.CreateGroup</b> method with the details. The
method's <i>lGroupID</i> parameter will be set to the group ID that you can use
to send messages to the group.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Once the group is created, you
then add players by calling <b>DirectPlay8Peer.AddPlayerToGroup</b>. DirectPlay
will then call all members' <b>DirectPlay8Event.AddRemovePlayerGroup</b> with
the IDs of the group and the player that was just added.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Once the group is established,
you can send data to the group by calling <b>DirectPlay8Peer.SendTo</b>, with
the <i>idSend</i> parameter set to the group ID. DirectPlay will call all group
members' <b>DirectPlay8Event.Receive</b> method with the data. </p>

<p class=MsoNormal style='margin-bottom:6.0pt'>To remove a player from a group,
call <b>DirectPlay8Peer.RemovePlayerFromGroup</b>. DirectPlay will call the
session members' <b>DirectPlay8Event.AddRemovePlayerGroup </b>method with the
player's ID.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Finally, when you no longer need
the group, you can destroy it by calling <b>DirectPlay8Peer.DestroyGroup</b>.
DirectPlay will call all session members' <b>DirectPlay8Event.DestroyGroup</b>
method with the group ID.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<h3 style='page-break-after:avoid'>Leaving a Peer-to-Peer Session</h3>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>To leave a session, terminate
the connection by calling <b>IDirectPlay8Peer::Close</b>. The session members
will be notified with a<b> DPN_MSGID_DESTROY_PLAYER</b> message.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[Visual Basic]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>To leave a session, terminate
the connection by calling <b>DirectPlay8Peer.Close</b>. Microsoft<span
style='font-size:7.0pt'>� </span>DirectPlay<span style='font-size:7.0pt'>�</span>
will call the session members <b>DirectPlay8Event.DestroyPlayer</b> method with
the <i>lPlayerID</i> parameter set to the player's ID.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>If you are the session host,
leaving also terminates the session unless you configured the session to allow
host migration. See Host Migration for details.</p>

<h3 style='page-break-after:avoid'>Terminating a Peer-to-Peer Session</h3>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>When the session is over, the
host should terminate the session by calling <b>IDirectPlay8Peer::TerminateSession</b>.
This method terminates the session even if host-migration is enabled. All
session members will be notified by a <b>DPN_MSGID_TERMINATE_SESSION</b>
message. You should then perform any necessary cleanup. To start another
session, you must first call <b>IDirectPlay8Peer::Close</b>, and then <b>IDirectPlay8Peer::Initialize</b>.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>If you registered your
application as available for connection by calling <b>IDirectPlay8LobbiedApplication::SetAppAvailable</b>,
a lobby client can offer to connect you to a new session by sending your
lobbied application message handler a <b>DPL_MSGID_CONNECT</b> message. You
must have first called <b>IDirectPlay8Peer::Close</b> and <b>IDirectPlay8Peer::Initialize</b>.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[Visual Basic]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>When the session is over, the
host should terminate the session by calling <b>DirectPlay8Peer.TerminateSession</b>.
This method terminates the session even if host-migration is enabled. Microsoft<span
style='font-size:7.0pt'>� </span>DirectPlay<span style='font-size:7.0pt'>�</span>
will notify all session members by calling their <b>DirectPlay8Event.TerminateSession</b>
method. You should then perform any necessary cleanup. To start another
session, you must first call <b>DirectPlay8Peer.Close</b>, and then <b>DirectPlay8Peer.RegisterMessageHandler</b>.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>If you registered your
application as available for connection by calling <b>DirectPlay8LobbiedApplication.SetAppAvailable</b>
a lobby client can offer to connect you to a new session by calling your <b>DirectPlay8LobbyEvent.Connect</b>
method. You must have first called <b>DirectPlay8Peer.Close</b> and <b>DirectPlay8.RegisterMessageHandler</b>.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<h2 style='page-break-after:avoid'>Client/Server Sessions</h2>

<p class=MsoNormal style='margin-bottom:6.0pt'>A client/server session consists
of a collection of players, or clients, connected to a central server. As far
as Microsoft<span style='font-size:7.0pt'>� </span>DirectPlay<span
style='font-size:7.0pt'>�</span> is concerned, a client has no knowledge of any
other clients, only the server. The messaging needed to run the game is between
the individual clients and the server. DirectPlay does not provide direct
client-to-client messaging, as it does for peer-to-peer sessions.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>A client/server session requires
two distinctly different applications:.</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� The server application runs on a
remote server. At a minimum, it serves as a central messaging hub and game
host. The server must receive and handle all incoming messages from the
clients, and send appropriate messages back out. Any transfer of data from one
client to another must be handled by the server application.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� A client application runs on
each players' computer. The primary function of this application is to handle
the UI, and keep the player's game state synchronized with the server. </span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'>There are certain aspects of the
session that can be handled by only one of these applications. For instance,
updating a player's video display can only be done by the client application.
However, many aspects of the processing needed to maintain the game universe
can, at least in principle, be done by either application. Writing an effective
client/server game requires some careful consideration of how to divide the
processing chores between the two applications.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>This document describes the
basic principles of client server games, and outlines how to implement client
and server applications.</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Initiating a Client/Server
Session</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Selecting a Service Provider for
a Client</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Selecting a Client/Server Host</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Connecting to a Client/Server
Session</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Managing a Client/Server Session</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Normal Client/Server Game Play</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Leaving a Client/Server Session</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Terminating a Client/Server
Session</span></p>

<h3 style='page-break-after:avoid'>Initiating a Client/Server Session</h3>

<p class=MsoNormal style='margin-bottom:6.0pt'>A client/server game can be
launched through a lobby, or directly by the server application.</p>

<h4 style='page-break-after:avoid'>The Server Application</h4>

<p class=MsoNormal style='margin-bottom:6.0pt'>Client/server games are often
arranged through lobbies. The most straightforward way to launch the server is
to implement it as a <i>lobbyable</i> application. This approach provides a way
to launch the server, and supports communication between server and lobby
during the course of the session. See DirectPlay Lobbies for further
discussion.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>A server can also be directly
launched, and then advertise itself as available and wait for clients to
connect. See Selecting a Client/Server Host for details.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>Once the server application has
been launched, it should initialize itself by calling <b>IDirectPlay8Server::Initialize</b>.
As with other similar Microsoft<span style='font-size:7.0pt'>� </span>DirectPlay<span
style='font-size:7.0pt'>�</span> methods, the primary purpose of initialization
is to provide DirectPlay with a pointer to your callback message handler. You
should also call <b>IDirectPlay8Server::SetServerInfo</b> to describe the
current game. Clients cannot connect to a server until this method has been
called.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[Visual Basic]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>Once the server application has
been launched, it should register it's <b>DirectPlay8Event</b> notification
handler object. The <b>DirectPlay8Event</b> object is essentially an event
handler that receives notifications from Microsoft<span style='font-size:7.0pt'>�
</span>DirectPlay<span style='font-size:7.0pt'>�</span>. It is not provided by
DirectPlay and must be implemented by your application. See the reference
documentation for details. You should also call <b>DirectPlay8Server.SetServerInfo</b>
to describe the current game. Clients cannot connect to a server until this
method has been called.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<h4 style='page-break-after:avoid'>The Client Application</h4>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>One of the first steps you
should take is to determine whether your game was lobby-launched. To do so,
create and initialize a lobbied application object
(CLSID_DirectPlay8LobbiedApplication). When you do so, you pass the object a
pointer to your lobbied application message handler. This message handler
receives messages directly from the lobbied application object, and indirectly
from the lobby client and the lobby.</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� If the application was
lobby-launched, the <b>IDirectPlay8LobbiedApplication::Initialize</b> method
returns a connection handle for the lobby client and a <b>DPL_MSGID_CONNECT</b>
message is sent to your lobbied application message handler. The <b>pdplConnectionSettings
</b>member of the associated structure points to a <b>DPL_CONNECTION_SETTINGS </b>structure
that contains connection information such as an address object for the server.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� If the application was not lobby
launched, you will receive neither the connection handle, nor the message.
However, if you call <b>IDirectPlay8LobbiedApplication::SetAppAvailable</b>, a
lobby client can later connect your running application to a session by sending
your lobbied application message handler a <b>DPL_MSGID_CONNECT</b> message.</span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'>You should also create and
initialize a client object (CLSID_DirectPlay8Client). This object will be your
primary means of communicating with Microsoft<span style='font-size:7.0pt'>� </span>DirectPlay<span
style='font-size:7.0pt'>�</span> and the server. If you want to have multiple
players in the session, you must create a separate instance of this object for
each player.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[Visual Basic]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>One of the first steps you
should take is to determine whether your game was lobby-launched. To do so,
create a <b>DirectPlay8LobbiedApplication</b> object and a <b>DirectPlay8LobbyEvent
</b>object. Register the <b>DirectPlay8LobbyEvent</b> object with Microsoft<span
style='font-size:7.0pt'>� </span>DirectPlay<span style='font-size:7.0pt'>�</span>
by calling <b>DirectPlay8LobbiedApplication.RegisterMessageHandler</b>. The <b>DirectPlay8LobbyEvent</b>
object is essentially an event handler that receives notifications directly
from the lobbied application object, and indirectly from the lobby client and
the lobby. It is not provided by DirectPlay and must be implemented by your
application. See the reference documentation for details.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>If the application was
lobby-launched, DirectPlay will call your <b>DirectPlay8LobbyEvent.Connect</b>
method. The <i>dlNotify</i> parameter will contain a <b>DPL_MESSAGE_CONNECT</b>
type with connection information. such as address objects for the members of
the session.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>You should also create a <b>DirectPlay8Client</b>
object and register a <b>DirectPlay8Event</b> notification handler object by
calling <b>DirectPlay8Client.RegisterMessageHandler</b>. These objects will be
your primary means of communicating with the server.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<h3 style='page-break-after:avoid'>Selecting a Service Provider for a Client</h3>

<p class=MsoNormal style='margin-bottom:6.0pt'>The service provider is your
network connection. Most games use either the TCP/IP or modem service provider,
but Microsoft<span style='font-size:7.0pt'>� </span>DirectPlay<span
style='font-size:7.0pt'>�</span> also provides support for serial and IPX
connections. </p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>If your user was connected to
the session by a lobby client, you can determine the appropriate service
provider by examining the <b>DPL_CONNECTION_SETTINGS </b>structure that
accompanies the <b>DPL_MSGID_CONNECT</b> message. Otherwise, you may need to
determine which service provider to use, perhaps by querying the user. You can
use the client object's <b>IDirectPlay8Client::EnumServiceProviders</b> method
to enumerate the available service providers. See Using DirectPlay Enumerations
for further discussion.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[Visual Basic]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>If your user was connected to
the session by a lobby client, you can determine the appropriate service
provider by examining the <b>DPL_CONNECTION_SETTINGS </b>type that you receive
when DirectPlay calls your <b>DirectPlay8LobbyEvent.Connect</b>. Otherwise, you
may need to determine which service provider to use, perhaps by querying the
user. You can use the client object's <b>DirectPlay8Client.GetServiceProvider</b>
method to enumerate the available service providers. See Using DirectPlay
Enumerations for further discussion.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>Once you have selected a service
provider, you can then create a DirectPlay address object for your user (a <i>device
address)</i>. You will use this address to identify your device with a number
of DirectPlay methods. See DirectPlay Addressing for a detailed discussion of
DirectPlay addresses and address objects.</p>

<h3 style='page-break-after:avoid'>Selecting a Client/Server Host</h3>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>By definition, the server
application hosts the session. To join a session, a client application must
determine the host server's address. A common way to select a host is through a
lobby server. In that case, when a user's application is connected to the
session, the connection settings that you receive with the <b>DPL_MSGID_CONNECT</b>
message include the host's address object. The <b>pdp8HostAddress</b> member of
the associate structure points to an address object with the host's address.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Servers using an IP or IPX
service provider can also create a <i>broadcast session,</i> perhaps on a LAN
subnet, by advertising themselves as session hosts. To create a broadcast
session, specify call <b>IDirectPlay8Server::SetServerInfo</b> specify the
server settings. Then call <b>IDirectPlay8Server::Host</b> to advertise the
server as a session host. You specify the configuration of the game by
assigning values the <b>DPN_APPLICATION_DESC</b> structure that is passed
through <i>pdnAppDesc</i> parameter of <b>IDirectPlay8Server::Host</b>.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>To allow your user to look at
the available sessions and hosts, a client application can query for available
hosts by calling <b>IDirectPlay8Client::EnumHosts</b>. Once the user has
selected a host, you can request a connection.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[Visual Basic]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>By definition, the server
application hosts the session. To join a session, a client application must
determine the host server's address. A common way to select a host is through a
lobby server. In that case, when a user's application is connected to the
session, the connection settings that you receive when your <b>DirectPlay8LobbyEvent.Connect</b>
method is called includes a connection ID and the host's address.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Servers using an IP or IPX
service provider can also create a <i>broadcast session,</i> perhaps on a LAN
subnet, by advertising themselves as session hosts. To create a broadcast
session, specify call <b>DirectPlay8Server.SetServerInfo</b> specify the server
settings. Then call <b>DirectPlay8Server.Host</b> to advertise the server as a
session host. You specify the configuration of the game by assigning values the
<b>DPN_APPLICATION_DESC</b> structure that is passed through <i>AppDesc</i>
parameter of <b>DirectPlay8Server.Host</b>.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>To allow your user to look at
the available sessions and hosts, a client application can query for available
hosts by calling <b>DirectPlay8Client.EnumHosts</b>. Once the user has selected
a host, you can request a connection.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<h3 style='page-break-after:avoid'>Connecting to a Client/Server Session</h3>

<p class=MsoNormal style='margin-bottom:6.0pt'>All clients must explicitly join
the session by connecting to the host, even if the session has been arranged
through a lobby. A connection establishes the client as a member of the
session, and provides the host with the information it needs to communicate
with the client. The host has the option of accepting or rejecting a connection
request.</p>

<h4 style='page-break-after:avoid'>The Server Application</h4>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>When a client attempts to join a
session, the host receives a <b>DPN_MSGID_INDICATE_CONNECT</b> message. To
accept the player into the session, return S_OK. Returning any other value
rejects the request. In either case, the client will receive a <b>DPN_MSGID_CONNECT_COMPLETE</b>
message that contains your response. You can define a player context value at
this time, or wait until you receive a <b>DPN_MSGID_CREATE_PLAYER</b> message.
See Using Player Context Values for more discussion of player context values.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>If the player is successfully
added to the session, all clients and the server will receive a <b>DPN_MSGID_CREATE_PLAYER</b>
message with the new player's ID (DPNID). If you want to define a player
context value, and have not yet done so, you must define it before your message
handler returns from handling this message. Once it has done so, you cannot
change the player context value.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[Visual Basic]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>When a client attempts to join a
session, the Microsoft<span style='font-size:7.0pt'>� </span>DirectPlay<span
style='font-size:7.0pt'>�</span> calls the server's <b>DirectPlay8Event.IndicateConnect</b>
method. To accept the player into the session, set the method's <i>fRejectMsg</i>
parameter to False before returning. Setting <i>fRejectMsg</i> to True rejects
the request. In either case, the player's <b>DirectPlay8Event.ConnectComplete</b>
method will be called with the response. If the host accepted the connection, <b>hResultCode
</b>member<b> </b>of the <b>DPNMSG_CONNECT_COMPLETE</b> type will be set to 0.
If the request was rejected or failed for some other reason, <b>hResultCode</b>
will be set to an error code.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>If the player is successfully
added to the session, DirectPlay will call the <b>DirectPlay8Event.CreatePlayer</b>
method for the server and all client's with the new player's ID (DPNID).</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<h4 style='page-break-after:avoid'>The Client Application</h4>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>To connect to a session, you
must have the address of the session host. If your application was connected by
a lobby client, you can obtain the host's address by calling <b>IDirectPlay8LobbiedApplication::GetConnectionSettings</b>.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>If you not have the address of a
session host and you are using either an IP or IPX service provider, you can
look for broadcast sessions by calling <b>IDirectPlay8Client::EnumHosts </b>and
enumerating the available hosts. You can also obtain the address by enumerating
the available hosts. The information returned by the enumeration includes each
host's address, the device use to reach the host, and a <b>DPN_APPLICATION_DESC</b>
structure that describes the associated session.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>To ask to join a session, call <b>IDirectPlay8Client::SetClientInfo</b>
to set your player's name, and then call <b>IDirectPlay8Client::Connect</b>
with the selected host's address to connect to the session.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Your message handler will
receive a <b>DPN_MSGID_CONNECT_COMPLETE </b>message with the host's response.
If the host accepted the connection, the <b>hResultCode</b> member of the
associated structure will be set to S_OK. If not, <b>hResultCode</b> will be
set to DPNERR_HOSTREJECTEDCONNECTION.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[Visual Basic]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>To connect to a session, you
must have the address of the session host. If your application was connected by
a lobby client, you can obtain the host's address by calling <b>DirectPlay8LobbiedApplication.GetConnectionSettings</b>.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>If you not have the address of a
session host and you are using either an IP or IPX service provider, you can
look for broadcast sessions by calling <b>DirectPlay8Client.EnumHosts </b>and
enumerating the available hosts. You can also obtain the address by enumerating
the available hosts. The information returned by the enumeration includes each
host's address, the device use to reach the host, and a <b>DPN_APPLICATION_DESC</b>
type that describes the associated session.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>To ask to join a session, call <b>DirectPlay8Client.SetClientInfo</b>
to set your player's name, and then call <b>DirectPlay8Client.Connect</b> with
the selected host's address to connect to the session.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Microsoft<span style='font-size:
7.0pt'>� </span>DirectPlay<span style='font-size:7.0pt'>�</span> will call your
<b>DirectPlay8Event.ConnectComplete</b> method with the host's response. If the
host accepted the connection, the <b>hResultCode </b>member<b> </b>of the <b>DPNMSG_CONNECT_COMPLETE</b>
type will be set to 0. If the request was rejected or failed for some other
reason, <b>hResultCode</b> will be set to an error code.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<h3 style='page-break-after:avoid'>Managing a Client/Server Session</h3>

<p class=MsoNormal style='margin-bottom:6.0pt'>As host, the server is
responsible for managing the course of the session. The details will depend on
how the application is designed, but a session host's duties include, at a
minimum,:</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Managing the list of session
members and their network addresses. Microsoft</span><span style='font-size:
7.0pt;font-family:"Times New Roman",serif'>� </span><span style='font-family:
"Times New Roman",serif'>DirectPlay</span><span style='font-size:7.0pt;
font-family:"Times New Roman",serif'>�</span><span style='font-family:"Times New Roman",serif'>
handles some of this task, but server applications typically need to manage
more player data than is provided by DirectPlay.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Deciding whether a new user is
allowed to join the session.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Providing new users with the
current game state.</span></p>

<p class=Le>&nbsp;</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>When a player attempts to join a
session, the host receives a <b>DPN_MSGID_INDICATE_CONNECT</b> message. To
accept the player into the session return S_OK. Returning any other value
rejects the connection request. In either case, the player will receive a <b>DPN_MSGID_CONNECT_COMPLETE</b>
message that contains your response.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>The host can remove a player
from the session by calling <b>IDirectPlay8Server::DestroyClient</b>. </p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[Visual Basic]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>When a player attempts to join a
session, DirectPlay calls the host's <b>DirectPlay8Event.IndicateConnect</b>
method. To accept the player into the session set <i>fRejectMsg</i> to False.
Setting <i>fRejectMsg</i> to any other value rejects the request. In either
case, DirectPlay calls the player's <b>DirectPlay8Event.ConnectComplete</b>
method with the response to the request.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>The host can remove a player
from the session by calling <b>DirectPlay8Server.DestroyClient</b>. </p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<h3 style='page-break-after:avoid'>Normal Client/Server Game Play</h3>

<p class=MsoNormal style='margin-bottom:6.0pt'>In Microsoft<span
style='font-size:7.0pt'>� </span>DirectPlay<span style='font-size:7.0pt'>�</span>,
a message is essentially a block of game-related data that is sent from client
to server or vice versa. DirectPlay does not specify the contents or format of
the data block, it just provides a mechanism to transmit the data. Once the
game is underway, each client will normally send a constant stream of messages
to the server, and vice versa, for the duration of the game. The primary
purpose of these messages is to keep the game state synchronized, so that each
user's application displays the same UI. However, messages can also be used for
a variety of other game-specific purposes.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>For many games, especially
rapidly changing ones, you may have to manage your messaging carefully.
DirectPlay throttles outgoing messages to a level that can be handled by the
target. You will have be careful that you do not send messages too rapidly, and
ensure that the most important messages get through. See Basic Networking for a
discussion of how to effectively handle DirectPlay messaging.</p>

<h5 style='page-break-after:avoid'>The Server Application</h5>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>To send a message to a client,
call <b>IDirectPlay8Server::SendTo</b>. The client will receive a <b>DPN_MSGID_RECEIVE
</b>message with the data. </p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[Visual Basic]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>To send a message to a client,
call <b>DirectPlay8Server.SendTo</b>. DirectPlay will call the client's <b>DirectPlay8Event.Receive</b>
method with the data. </p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<h5 style='page-break-after:avoid'>The Client Application</h5>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>To send a message to the server,
call <b>IDirectPlay8Client::Send</b>. The server will receive a <b>DPN_MSGID_RECEIVE
</b>message with the data. </p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[Visual Basic]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>To send a message to the server,
call <b>DirectPlay8Client.Send</b>. DirectPlay will call the server's <b>DirectPlay8Event.Receive</b>
method with the data. </p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<p class=Ns><span style='font-family:"Times New Roman",serif'>&nbsp;</span></p>

<p class=Nh>Note</p>

<p class=Np1>DirectPlay does not provide a mechanism for clients to communicate
with other clients, only with the server. Any client-client communication must
be implemented by the server application.</p>

<p class=Ne>&nbsp;</p>

<h4 style='page-break-after:avoid'>Using Groups</h4>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>Many games allow players to be
organized into groups. For example, in a squad-based game, every player in the
squad could be a member of a group. DirectPlay allows servers in a
client/server game to create groups of players. While DirectPlay groups
typically correspond to the groups that defined by the game, you are free to
create a group for any reason. DirectPlay groups are essentially a way to
simplify your messaging. Once you have defined a group, you can send a message
to every group member with a single <b>IDirectPlay8Server::SendTo</b> call. </p>

<p class=MsoNormal style='margin-bottom:6.0pt'>To create a DirectPlay group,
call <b>IDirectPlay8Server::CreateGroup</b>. Your message handler will then
receive a <b>DPN_MSGID_CREATE_GROUP</b> message with the details. The message
will include a group ID that is used to send messages to the group. Once the
group is created, you then add players by calling <b>IDirectPlay8Server::AddPlayerToGroup</b>.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Once the group is established,
you can send data to the group by calling <b>IDirectPlay8Server::SendTo</b>,
with the <i>dpnid</i> parameter set to the group ID. All group members will
then receive a <b>DPN_MSGID_RECEIVE</b> message with the data. </p>

<p class=MsoNormal style='margin-bottom:6.0pt'>To remove a player from a group,
call <b>IDirectPlay8Server::RemovePlayerFromGroup</b>. Finally, when you no
longer need the group, you can destroy it by calling <b>IDirectPlay8Server::DestroyGroup</b>
</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[Visual Basic]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>Many games allow players to be
organized into groups. For example, in a squad-based game, every player in the
squad could be a member of a group. DirectPlay allows servers in a
client/server game to create groups of players. While DirectPlay groups typically
correspond to the groups that defined by the game, you are free to create a
group for any reason. DirectPlay groups are essentially a way to simplify your
messaging. Once you have defined a group, you can send a message to every group
member with a single <b>DirectPlay8Server.SendTo</b> call. </p>

<p class=MsoNormal style='margin-bottom:6.0pt'>To create a DirectPlay group,
call <b>DirectPlay8Server.CreateGroup</b>. DirectPlay will call your <b>DirectPlay8Event.CreateGroup</b>
method with the details. The notification will include a group ID that is used
to send messages to the group. Once the group is created, you then add players
by calling <b>DirectPlay8Server.AddClientToGroup</b>.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Once the group is established,
you can send data to the group by calling <b>DirectPlay8Server.SendTo</b>, with
the <i>idSend</i> parameter set to the group ID. DirectPlay will then call the
group members' <b>DirectPlay8Event.Receive</b> method with the data. </p>

<p class=MsoNormal style='margin-bottom:6.0pt'>To remove a player from a group,
call <b>DirectPlay8Server.RemoveClientFromGroup</b>. Finally, when you no
longer need the group, you can destroy it by calling <b>DirectPlay8Server.DestroyGroup</b>.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<h3 style='page-break-after:avoid'>Leaving a Client/Server Session</h3>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>A client can leave a session by
calling <b>IDirectPlay8Client::Close</b>. The server is notified with a <b>DPN_MSGID_DESTROY_PLAYER</b>
message.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[Visual Basic]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>A client can leave a session by
calling <b>DirectPlay8Client.Close</b>. Microsoft<span style='font-size:7.0pt'>�</span>
DirectPlay<span style='font-size:7.0pt'>�</span> notifies the server by calling
its <b>DirectPlay8Event.DestroyPlayer</b> method.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<h3 style='page-break-after:avoid'>Terminating a Client/Server Session</h3>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>To terminate a client/server
session, the server calls <b>IDirectPlay8Server::Close</b>. There is no host
migration in a client/server session, so this method terminates all connections
and closes the session. The clients are notified of the session end by a <b>DPN_MSGID_TERMINATE_SESSION</b>
message. </p>

<p class=MsoNormal style='margin-bottom:6.0pt'>The server will then receive a <b>DPN_MSGID_DESTROY_PLAYER</b>
message for each player, including itself. <b>IDirectPlay8Server::Close </b>is
synchronous, and will not return until all the <b>DPN_MSGID_DESTROY_PLAYER</b>
messages have been processed. Once <b>IDirectPlay8Server::Close </b>has
returned, you can safely shut down the server application.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[Visual Basic]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>To terminate a client/server
session, the server calls <b>DirectPlay8Server.Close</b>. There is no host
migration in a client/server session, so this method terminates all connections
and closes the session. Microsoft<span style='font-size:7.0pt'>�</span>
DirectPlay<span style='font-size:7.0pt'>�</span> notifies the clients by
calling their <b>DirectPlay8Event.TerminateSession</b> method.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>DirectPlay then calls the
server's <b>DirectPlay8Event.DestroyPlayer</b> method for each player,
including itself. <b>DirectPlay8Server.Close </b>is synchronous, and will not
return until all the <b>DirectPlay8Event.DestroyPlayer </b>method calls<b> </b>have
been processed. Once <b>DirectPlay8Server.Close </b>has returned, you can
safely shut down the server application.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<h2 style='page-break-after:avoid'>DirectPlay Lobbies</h2>

<p class=MsoNormal style='margin-bottom:6.0pt'>A lobby is an application whose
primary purpose is to help users arrange multiplayer games. The lobby is
usually an application that is hosted on a remote server. The user visits the
lobby, typically through the Internet, and either sets up a game session or
joins a session started by someone else. The lobby application then launches
the group's individual game applications, and the game is underway. </p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Because many multiplayer games
are arranged through lobbies, most games based on Microsoft<span
style='font-size:7.0pt'>�</span> DirectPlay<span style='font-size:7.0pt'>�</span>
must be able to interact with lobby applications. Conversely, because most
lobbies will want to support DirectPlay-based games, the lobby application must
be able to interact with the game application. This document discusses how to
enable a Microsoft DirectX<span style='font-size:7.0pt'>�</span> game to
interact with a lobby, and vice versa.</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� DirectPlay Lobby Architecture</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Lobby Servers</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Lobby Clients</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Lobbyable Applications</span></p>

<h3 style='page-break-after:avoid'>DirectPlay Lobby Architecture</h3>

<p class=MsoNormal style='margin-bottom:6.0pt'>The process of arranging and
managing a session of a multiplayer game based on Microsoft<span
style='font-size:7.0pt'>�</span> DirectPlay<span style='font-size:7.0pt'>� </span>involves
five separate components. The lobby server application is a third-party
application that typically resides on a remote server and is accessed through
the Internet. The remaining four components are installed on each player's
computer.</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� <i>Lobby client</i>. The lobby
client is a third-party application that communicates with the lobby server. It
also communicates with the user's game application through the DirectPlay lobby
client object.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� <i>Lobbyable</i> <i>game
application</i>. The lobbyable game application is a third-party application
that uses the DirectPlay lobbied application object to communicate with the
lobby client, and through the lobby client with the lobby server.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� <i>DirectPlay lobby client
object</i>.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� <i>DirectPlay lobbied
application object</i>.</span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'>The two DirectPlay objects act
as links between the game application and the lobby client. They communicate
with each other through private interfaces. The following graphic shows how
these pieces are linked, and how they communicate.:</p>

<p class=Art><span style='font-family:"Times New Roman",serif'><img width=390
height=343 id="Picture 4" src="dplay_files/image003.jpg"></span></p>

<h3 style='page-break-after:avoid'>Lobby Servers</h3>

<p class=MsoNormal style='margin-bottom:6.0pt'>The lobby server is an
application whose primary purpose is to enable players to meet and arrange
games. It is typically located on a remote computer, and accessed over the
Internet. Lobby servers often perform a variety of other functions such as
hosting chat rooms, posting news and information, and selling merchandise.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>To manage multiplayer games, a
lobby server typically handles a variety of tasks, including:</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Managing the network addresses
of the various game sessions and players.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Launching a session by launching
the associated game applications on the players' computers.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Adding players to an ongoing
session.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Connecting the various computers
in a session to the correct network addresses.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Keeping track of changes in the
session, such as players leaving the game or changes in the game's host.</span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'>The details of the lobby server
application depend on what kind of services the vendor wants to offer.
Microsoft<span style='font-size:7.0pt'>�</span> DirectPlay<span
style='font-size:7.0pt'>�</span> does not specify how a lobby server should be
implemented nor how it should communicate with its users' computers. However,
lobby vendors must implement and distribute to their users a lobby client that
is compatible with DirectPlay.</p>

<h3 style='page-break-after:avoid'>Lobby Clients</h3>

<p class=MsoNormal style='margin-bottom:6.0pt'>A lobby client is an application
that is implemented by the lobby server vendor and installed on each player's
computer. It handles communication between the players and their game
applications, and the lobby server. A common way to install a lobby client is
to have the user download it from the lobby server's Web site as part of the
sign-up procedure.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>The following is a typical
scenario.</p>

<p class=Ln1>�� 1.� A new player goes to the Web site and signs up.</p>

<p class=Ln1>�� 2.� As part of the sign-up procedure, the lobby client is
downloaded to the client's computer.</p>

<p class=Ln1>�� 3.� The player determines which to play and asks to join a
session.</p>

<p class=Ln1>�� 4.� The Web site launches the lobby client on the player's
computer. A typical launch mechanism is a URL that points to the lobby client's
executable file.</p>

<p class=Ln1>�� 5.� The lobby client handles the mechanics of arranging the
session, and then launches the user's game application.</p>

<p class=Ln1>�� 6.� If the game is a lobbyable application, the lobby client
enables the game application to communicate with the lobby server. This
connection enables the lobby server to keep track of events such as players
entering and leaving the game and host migration.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Lobby clients do not necessarily
have to be linked to a remote server. In another scenario the user launches the
lobby client directly. The lobby client then lists the available games and
sessions, perhaps among the people connected to the user's LAN subnet. Once the
user chooses a game and session, the lobby client launches the game. </p>

<p class=MsoNormal style='margin-bottom:6.0pt'>This section discusses some the
general features of a lobby client. For more information on communicating
between a lobby client and its associated lobby server, see Communicating with
a Lobbyable Game.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>For more information on
implementation details, see Implementing a Lobby Client or the LobbyClient
sample application included in the SDK.</p>

<h4 style='page-break-after:avoid'>Communicating with a Lobbyable Game</h4>

<p class=MsoNormal style='margin-bottom:6.0pt'>Communication between a lobby
client and its associated lobby server can be handled in any way that is
convenient. Microsoft<span style='font-size:7.0pt'>�</span> DirectPlay<span
style='font-size:7.0pt'>�</span> specifies only how the lobby client must
communicate with a lobbyable game application.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>Lobby clients do not communicate
directly with game applications. Instead, they communicate with the DirectPlay
lobby client object (CLSID_DirectPlay8LobbyClient) through its <b>IDirectPlay8LobbyClient</b>
interface. If the game application is lobbyable, the lobbied application object
then passes messages to the game. The <b>IDirectPlay8LobbyClient</b> interface
enables the lobby client to do the following.</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Enumerate the lobbyable
applications on the user's system.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Launch the application, if it is
not already running, and connect it to the session.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Release the application from a
session, and close the link with the lobby client</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Send a message to a lobbied
application that was launched or connected by the lobby client.</span></p>

<p class=Ns><span style='font-family:"Times New Roman",serif'>&nbsp;</span></p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[Visual Basic]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>Lobby clients do not communicate
directly with game applications. Instead, they communicate with the <b>DirectPlay8LobbyClient</b>
object. If the game application is lobbyable, the lobbied application object
then passes messages to the game. The <b>DirectPlay8LobbyClient</b> object
enables the lobby client to do the following.</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Enumerate the lobbyable
applications on the user's system.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Launch the application, if it is
not already running, and connect it to the session.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Release the application from a
session, and close the link with the lobby client</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Send a message to a lobbied
application that was launched or connected by the lobby client.</span></p>

<p class=Ns><span style='font-family:"Times New Roman",serif'>&nbsp;</span></p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<p class=Nh>Note</p>

<p class=Np1>A DirectPlay lobby client can launch any application, whether or
not it is lobbyable. However, only lobbyable applications can use DirectPlay to
communicate back to the lobby client during the course of the game.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>The lobby client object
communicates with the lobby client through a callback function that is
implemented by the lobby client. A function pointer is passed to the lobby
client object during initialization. This callback function enables the lobby
client object to send the lobby client information such as:</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[Visual Basic]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>The lobby client object
communicates with the lobby client through a <b>DirectPlay8LobbyEvent</b>
message handler object. The <b>DirectPlay8LobbyEvent</b> object is essentially
an event handler that receives notifications directly from the lobby client
object, and indirectly from the application. It is not provided by DirectPlay
and must be implemented by your application. See the reference documentation for
details. You must register this object with DirectPlay by calling <b>DirectPlay8LobbyClient.RegisterMessageHandler</b>.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>The <b>DirectPlay8LobbyEvent</b>
object enables the lobby client object to send the lobby client information
such as:</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Connection information.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Connection status.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Session status, including
connection, disconnection, and host migration.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Messages from the application to
the lobby client.</span></p>

<h5 style='page-break-after:avoid'>Launching an Application</h5>

<p class=MsoNormal style='margin-bottom:6.0pt'>When you launch an application,
you can attempt to pass a block of game-specific information to the
application. When a lobbyable application is launched by a lobby client, the
application creates and initializes a lobbied application object. The information
is passed to the game through the initialization method. </p>

<p class=MsoNormal style='margin-bottom:6.0pt'>When the lobbied application
object is initialized, the lobby client receives a message indicating that the
user has been connected. One primary purpose of this message is to notify the
lobby client that the application is lobbyable. If the lobby client has not
received a connect message after a reasonable period of time following the
launch, the game is not lobbyable and you can stop attempting to make this
connection.</p>

<h5 style='page-break-after:avoid'>After Launching an Application</h5>

<p class=MsoNormal style='margin-bottom:6.0pt'>The lobby client has relatively
little to do once a lobbyable game is in progress. Depending on the game
topology, most of the user's messages are sent directly to the other players or
to the game server,. However, DirectPlay sends the lobby client messages in
response to events such as disconnection and host migration. These messages
enable the lobby client to pass such status changes to the lobby server. For
instance, if the host migrates, the lobby server can update its UI to indicate
the new host. </p>

<p class=MsoNormal style='margin-bottom:6.0pt'>The application can also pass
messages to the lobby client. This message can contain virtually anything, and
it can be used for any purpose. The lobby client typically passes the data to
the lobby server for processing. For example, at the end of the game, the
application might send a message that enables the lobby server to update its
high-score list.</p>

<h3 style='page-break-after:avoid'>Lobbyable Applications</h3>

<p class=MsoNormal style='margin-bottom:6.0pt'>Lobbyable applications are
designed to work with a lobby client based on Microsoft<span style='font-size:
7.0pt'>�</span> DirectPlay<span style='font-size:7.0pt'>�</span>. While a lobby
client can use DirectPlay to launch any application, lobbyable applications
have a number of advantages.</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� The lobby client receives
automatic updates when game status changes.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� The lobby client can use a
standard API to communicate with the application.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� The application can use a
standard API to communicate with the lobby client.</span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'>In short, DirectPlay virtually
eliminates the need for game-specific or lobby client-specific communication
code. You can use a standard API for everything with little or no modification
for the particular game or lobby client.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>This section discusses some of
the general features of a lobbyable application. For more information, see
Launching a Lobbyable Application.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>For a discussion of
implementation details, see Implementing a Lobbyable Application or SDK samples
such as SimplePeer, or StagedPeer.</p>

<h4 style='page-break-after:avoid'>Launching a Lobbyable Application</h4>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>One of the first things a
lobbyable application should do after it is launched is create a lobbied
application object. Among other things, this object enables your application to
determine whether it was lobby-launched. A lobbied application must also
implement a message-handler callback function to receive messages from the
lobby client. The basic procedure is:</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Create a lobbied application
object.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Initialize the object.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� If the initialization method
returns a valid connection handle, your application was lobby launched.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Examine the user context value
that is returned by the initialization method. This value might contain
game-specific information from the lobby client.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Examine the connection message
received through the lobbied application message handler. This message carries
with it a variety of information, including the ID that you will use to send
messages to the lobby client.</span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Once an application has been
successfully lobby launched, Microsoft<span style='font-size:7.0pt'>�</span>
DirectPlay<span style='font-size:7.0pt'>�</span> can automatically send status
updates to the lobby client when events such as host migration occur. To enable
automatic status updates, call the <b>RegisterLobby</b> method of the <b>IDirectPlay8Peer</b>,
<b>IDirectPlay8Client</b>, or <b>IDirectPlay8Server</b> interface. You can also
use the lobbied application interface to send messages to the lobby client.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Be aware that your message
handler function might receive messages from the lobby client before the
initialization method returns. In addition to the connection message, the
callback function receives messages when the lobby client changes connection
settings, or it breaks the connection. The lobby client can also send messages
directly to your message handler that contain game-specific information.</p>

<p class=Ns><span style='font-family:"Times New Roman",serif'>&nbsp;</span></p>

<p class=Nh>Note</p>

<p class=Np1>It is possible to receive messages from more than one thread. To
handle messaging properly, your lobbied application callback function should be
re-entrant.</p>

<p class=Ne>&nbsp;</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[Visual Basic]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>One of the first things a
lobbyable application should do after it is launched is create a <b>DirectPlay8LobbiedApplication</b>
object. Among other things, this object enables your application to determine
whether it was lobby-launched. A lobbied application must also implement a
message-handler callback function to receive messages from the lobby client.
The basic procedure is:</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Create a <b>DirectPlay8LobbiedApplication</b>
object.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Register a <b>DirectPlay8LobbyEvent</b>
message handler object by calling <b>DirectPlay8LobbiedApplication.RegisterMessageHandler</b>.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� If the application was
lobby-launched, DirectPlay will call your <b>DirectPlay8LobbyEvent.Connect</b>
method. The <i>dlNotify</i> parameter will contain a <b>DPL_MESSAGE_CONNECT</b>
type with connection information. such as address objects for the members of
the session.</span></p>

<p class=Ns><span style='font-family:"Times New Roman",serif'>&nbsp;</span></p>

<p class=Nh>Note</p>

<p class=Np1>The <b>DirectPlay8LobbyEvent</b> object is essentially an event
handler that receives notifications directly from the lobbied application
object, and indirectly from the lobby client and the lobby. It is not provided
by DirectPlay and must be implemented by your application. See the reference
documentation for details.</p>

<p class=Ne>&nbsp;</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Once an application has been
successfully lobby launched, Microsoft<span style='font-size:7.0pt'>�</span>
DirectPlay<span style='font-size:7.0pt'>�</span> automatically sends status
updates to the lobby client when events such as host migration occur. You can
also use the lobbied application interface to send messages to the lobby
client.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Be aware that your message
handler object might be called by the lobby client before the initialization
method returns. In addition to the connection message, the DirectPlay calls the
object when the lobby client changes connection settings, or it breaks the
connection. The lobby client can also send messages directly to your message
handler that contain game-specific information.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<h2 style='page-break-after:avoid'>Basic Networking</h2>

<p class=MsoNormal style='margin-bottom:6.0pt'>This section covers some basic
networking technology topics that you need to understand to write Microsoft<span
style='font-size:7.0pt'>�</span> DirectPlay<span style='font-size:7.0pt'>�</span>
applications. For a general discussion of networking technology, see one of the
standard texts on the subject, such as <i>Computer Networks</i> by Andrew
Tannenbaum.</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� <span style='position:relative;
top:-.5pt'>DirectPlay Service Providers</span></span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� DirectPlay Addressing</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� DirectPlay Protocol</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Optimizing Network Usage</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Using the DirectX Protocol in an
Application</span></p>

<h3 style='page-break-after:avoid'>DirectPlay Service Providers</h3>

<p class=MsoNormal style='margin-bottom:6.0pt'>Microsoft<span style='font-size:
7.0pt'>�</span> DirectPlay<span style='font-size:7.0pt'>�</span> provides your
application with a virtual network connection that enables you to communicate
with other computers in the same way, regardless of type of network involved.
To provide this level of abstraction, network connections are made through a
service provider. Once you have selected a service provider, your application
uses the appropriate DirectPlay methods to communicate with other computers in
a session. The service provider handles the details of communicating over the
selected network hardware.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>DirectPlay includes service
providers for four types of network connections: TCP/IP, IPX, modem, and
serial. See DirectPlay Addressing for a discussion of how to select a service
provider.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[Visual Basic</p>

</div>

<p class=Ns><span style='font-family:"Times New Roman",serif'>&nbsp;</span></p>

<p class=Nh>Note</p>

<p class=Np1>To use modems on Microsoft Windows<span style='font-size:7.0pt'>�</span>
95 systems, you must install version 2.0 of the Telephony API (TAPI). You can
download TAPI 2.0 from http://www.microsoft.com.</p>

<p class=Ne>&nbsp;</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<p class=Ns><span style='font-family:"Times New Roman",serif'>&nbsp;</span></p>

<p class=Nh>Note</p>

<p class=Np1>DirectPlay uses the telephony API (TAPI) to handle modem
communication. The use of this API means that the code that is used to answer
the phone must be in the message loop's thread. To use modems on Microsoft
Windows<span style='font-size:7.0pt'>�</span> 95 systems, you must install
version 2.0 of the Telephony API (TAPI). You can download TAPI 2.0 from
http://www.microsoft.com.</p>

<p class=Ne>&nbsp;</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<h3 style='page-break-after:avoid'>DirectPlay Addressing</h3>

<p class=MsoNormal style='margin-bottom:6.0pt'>To deliver messages, each
participant in a multiplayer game must have a unique address. Addresses can
refer either to the computer that your application is running on (<i>device
address</i>), or a computer that your application needs to communicate with (<i>host
address</i>). </p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>Microsoft<span style='font-size:
7.0pt'>�</span> DirectPlay<span style='font-size:7.0pt'>�</span> 8.0 represents
addresses in the form of a URL string. That address string is then encapsulated
in a DirectPlay address object that is passed as a parameter in or out of
methods such as <b>IDirectPlay8Peer::Connect</b>. </p>

<p class=MsoNormal style='margin-bottom:6.0pt'>This section describes two ways
to handle DirectPlay addresses.</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� DirectPlay URLs discusses how to
construct the address string directly.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� DirectPlay Address Objects
discusses how to manipulate the address string using the methods exposed by the
address object's IDirectPlay8Address interface.</span></p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[Visual Basic]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>Microsoft<span style='font-size:
7.0pt'>�</span> DirectPlay<span style='font-size:7.0pt'>�</span> 8.0 represents
addresses in the form of a URL string. That address string is then encapsulated
in a <b>DirectPlay8Address</b> object that is passed as a parameter in or out
of methods such as <b>DirectPlay8Peer.Connect</b>. </p>

<p class=MsoNormal style='margin-bottom:6.0pt'>This section describes two ways
to handle DirectPlay addresses.</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� DirectPlay URLs discusses how to
construct the address string directly.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� DirectPlay Address Objects
discusses how to manipulate the address string using the methods exposed by the
address object's IDirectPlay8Address interface.</span></p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<h4 style='page-break-after:avoid'>DirectPlay URLs</h4>

<p class=MsoNormal style='margin-bottom:6.0pt'>Microsoft<span style='font-size:
7.0pt'>�</span> DirectPlay<span style='font-size:7.0pt'>�</span> represents
addresses as URLs. In general, URLs are strings that consist of three basic
components in the following order: scheme, scheme separator, and data string.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>All DirectPlay addresses use
&quot;x-directplay&quot; as the scheme, and &quot;:/&quot; (a colon followed by
a forward slash) as the scheme separator. Using &quot;:/&quot; as a separator
implies that the data that follows is <i>opaque.</i> In other words, the data
string does not conform to any Internet standard and should be passed to the
receiving application without modification. All DirectPlay URLs thus have the
following general form.</p>

<p class=Ex>x-directplay:/[<i>data string</i>]</p>

<p class=Ex>&nbsp;</p>

<p class=Ns><span style='font-family:"Times New Roman",serif'>&nbsp;</span></p>

<p class=Nh>Note</p>

<p class=Np1>Do not use &quot;://&quot; (a colon followed by two forward
slashes) as a scheme separator. That separator implies that the data that
follows conforms to an Internet standard and can be interpreted as such. To
prevent confusion, DirectPlay flags any URL containing&quot;://&quot; as
invalid.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>This section discusses</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Data Strings</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Data Values</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Data Value Summary</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Sample URLs</span></p>

<p class=Le>&nbsp;</p>

<p class=Ne>&nbsp;</p>

<h5 style='page-break-after:avoid'>Data Strings</h5>

<p class=MsoNormal style='margin-bottom:6.0pt'>The data string holds address
information. The first part of a data string consists of a series of <i>keyname</i>=<i>value</i>
elements separated by semicolons (;). You can include optional user data by
putting a number sign (#) after the last value, followed by an
application-defined string. </p>

<p class=MsoNormal style='margin-bottom:6.0pt'>The key name is a lowercase
string that identifies the data and implicitly indicates what type of data is
contained in the value. For instance, the &quot;provider&quot; key name
indicates that the value contains a Microsoft<span style='font-size:7.0pt'>�</span>
DirectPlay<span style='font-size:7.0pt'>�</span> service provider GUID, in the
form of a GUID string. The following characters are reserved and should not be
used in value strings.</p>

<table class=MsoNormalTable border=0 cellspacing=0 cellpadding=0
 style='border-collapse:collapse'>
 <tr>
  <td width=224 valign=top style='width:168.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>Ampersand (&amp;)</p>
  </td>
  <td width=240 valign=top style='width:2.5in;padding:0in 0in 0in 0in'>
  <p class=Tp>Forward slash (/)</p>
  </td>
 </tr>
 <tr>
  <td width=224 valign=top style='width:168.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>At sign (@)</p>
  </td>
  <td width=240 valign=top style='width:2.5in;padding:0in 0in 0in 0in'>
  <p class=Tp>Number sign (#)</p>
  </td>
 </tr>
 <tr>
  <td width=224 valign=top style='width:168.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>Colon (:)</p>
  </td>
  <td width=240 valign=top style='width:2.5in;padding:0in 0in 0in 0in'>
  <p class=Tp>Question mark (?)</p>
  </td>
 </tr>
 <tr>
  <td width=224 valign=top style='width:168.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>Equal sign (=)</p>
  </td>
  <td width=240 valign=top style='width:2.5in;padding:0in 0in 0in 0in'>
  <p class=Tp>Semicolon (;)</p>
  </td>
 </tr>
</table>

<p class=Tes>&nbsp;</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>The first element in the data
string must be the provider. Other elements can follow in any order. A generic
URL looks something like this.</p>

<p class=Ex>x-directplay:/provider=%<i>provider GUID%;</i>[<i>keyname1=value1</i>];[<i>keyname2=value2</i>][...]#[<i>user
defined string</i>]</p>

<h5 style='page-break-after:avoid'>Data Values</h5>

<p class=MsoNormal style='margin-bottom:6.0pt'>The values that need to be
included in the data string depend on the particular service provider. Modem
providers, for instance, need a telephone number in their address, whereas LAN
providers might need a port number. This section provides a detailed description
of the standard data values. It also includes a key name that can be used in
place of the literal string. These names are defined in Dpaddr.h.</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Application Instance</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Baud</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Device</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Flow Control</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Host Name</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Parity</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Phone Number</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Port</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Program</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Provider</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Stop Bits</span></p>

<h6 style='page-break-after:avoid'>Application Instance</h6>

<p class=MsoNormal style='margin-bottom:6.0pt'>An optional GUID that identifies
an application instance. This value is used when specifying the game that is to
be connected to.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'><i>Key Name:</i>
DPNA_KEY_APPLICATION_INSTANCE</p>

<p class=MsoNormal style='margin-bottom:6.0pt'><i>Key String</i>:
&quot;applicationinstance&quot;</p>

<p class=MsoNormal style='margin-bottom:6.0pt'><i>Data Type</i>: GUID</p>

<p class=MsoNormal style='margin-bottom:6.0pt'><i>Providers</i>: All</p>

<p class=MsoNormal style='margin-bottom:6.0pt'><i>Valid Values</i>: Any valid
application instance GUID</p>

<h6 style='page-break-after:avoid'>Baud</h6>

<p class=MsoNormal style='margin-bottom:6.0pt'>The baud rate</p>

<p class=MsoNormal style='margin-bottom:6.0pt'><i>Key Name:</i> DPNA_KEY_BAUD</p>

<p class=MsoNormal style='margin-bottom:6.0pt'><i>Key String</i>: &quot;baud&quot;</p>

<p class=MsoNormal style='margin-bottom:6.0pt'><i>Data Type</i>: DWORD</p>

<p class=MsoNormal style='margin-bottom:6.0pt'><i>Providers</i>: Modem and
serial</p>

<p class=MsoNormal style='margin-bottom:6.0pt'><i>Valid Values</i>: Any valid
baud rate. You can set this value to the appropriate integer, or you can use
one of the following predefined values from Dpaddr.h.</p>

<table class=MsoNormalTable border=0 cellspacing=0 cellpadding=0
 style='border-collapse:collapse'>
 <tr>
  <td width=224 valign=top style='width:168.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNA_BAUD_RATE_9600</p>
  </td>
 </tr>
 <tr>
  <td width=224 valign=top style='width:168.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNA_BAUD_RATE_14400</p>
  </td>
 </tr>
 <tr>
  <td width=224 valign=top style='width:168.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNA_BAUD_RATE_19200</p>
  </td>
 </tr>
 <tr>
  <td width=224 valign=top style='width:168.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNA_BAUD_RATE_38400</p>
  </td>
 </tr>
 <tr>
  <td width=224 valign=top style='width:168.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNA_BAUD_RATE_56000</p>
  </td>
 </tr>
</table>

<p class=Tes>&nbsp;</p>

<h6 style='page-break-after:avoid'>Device</h6>

<p class=MsoNormal style='margin-bottom:6.0pt'>A GUID that identifies the
device on the local computer that will be used. If the service provider
supports all adapters, you do not need to specify a device.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'><i>Key Name:</i> DPNA_KEY_DEVICE</p>

<p class=MsoNormal style='margin-bottom:6.0pt'><i>Key String</i>:
&quot;device&quot;</p>

<p class=MsoNormal style='margin-bottom:6.0pt'><i>Data Type</i>: GUID</p>

<p class=MsoNormal style='margin-bottom:6.0pt'><i>Providers</i>: All, but for
device addresses only, not host addresses</p>

<p class=MsoNormal style='margin-bottom:6.0pt'><i>Valid Values</i>: Any valid
device GUID.</p>

<h6 style='page-break-after:avoid'>Flow Control</h6>

<p class=MsoNormal style='margin-bottom:6.0pt'>The type of flow control to be
used</p>

<p class=MsoNormal style='margin-bottom:6.0pt'><i>Key Name:</i>
DPNA_KEY_FLOWCONTROL</p>

<p class=MsoNormal style='margin-bottom:6.0pt'><i>Key String</i>:
&quot;flowcontrol&quot;</p>

<p class=MsoNormal style='margin-bottom:6.0pt'><i>Data Type</i>: String</p>

<p class=MsoNormal style='margin-bottom:6.0pt'><i>Providers</i>: Serial and
modem</p>

<p class=MsoNormal style='margin-bottom:6.0pt'><i>Valid Values</i>: Any of the
following predefined values from Dpaddr.h.</p>

<table class=MsoNormalTable border=0 cellspacing=0 cellpadding=0
 style='border-collapse:collapse'>
 <tr>
  <td width=224 valign=top style='width:168.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNA_FLOW_CONTROL_NONE</p>
  </td>
  <td width=240 valign=top style='width:2.5in;padding:0in 0in 0in 0in'>
  <p class=Tp>DPNA_FLOW_CONTROL_DTR</p>
  </td>
 </tr>
 <tr>
  <td width=224 valign=top style='width:168.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNA_FLOW_CONTROL_XONXOFF</p>
  </td>
  <td width=240 valign=top style='width:2.5in;padding:0in 0in 0in 0in'>
  <p class=Tp>DPNA_FLOW_CONTROL_RTSDTR</p>
  </td>
 </tr>
 <tr>
  <td width=224 valign=top style='width:168.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNA_FLOW_CONTROL_RTS</p>
  </td>
  <td width=240 valign=top style='width:2.5in;padding:0in 0in 0in 0in'>
  <p class=Tp>&nbsp;</p>
  </td>
 </tr>
</table>

<p class=Tes>&nbsp;</p>

<h6 style='page-break-after:avoid'>Host Name</h6>

<p class=MsoNormal style='margin-bottom:6.0pt'>The name of a remote host
computer</p>

<p class=MsoNormal style='margin-bottom:6.0pt'><i>Key Name:</i>
DPNA_KEY_HOSTNAME</p>

<p class=MsoNormal style='margin-bottom:6.0pt'><i>Key String</i>:
&quot;hostname&quot;</p>

<p class=MsoNormal style='margin-bottom:6.0pt'><i>Data Type</i>: String</p>

<p class=MsoNormal style='margin-bottom:6.0pt'><i>Providers</i>: All, but for
host addresses only, not device addresses</p>

<p class=MsoNormal style='margin-bottom:6.0pt'><i>Valid Values</i>: A
fully-qualified host name, or a dotted address.</p>

<h6 style='page-break-after:avoid'>Parity</h6>

<p class=MsoNormal style='margin-bottom:6.0pt'>The parity of the connection</p>

<p class=MsoNormal style='margin-bottom:6.0pt'><i>Key Name:</i> DPNA_KEY_PARITY</p>

<p class=MsoNormal style='margin-bottom:6.0pt'><i>Key String</i>:
&quot;parity&quot;</p>

<p class=MsoNormal style='margin-bottom:6.0pt'><i>Data Type</i>: String</p>

<p class=MsoNormal style='margin-bottom:6.0pt'><i>Providers</i>: Serial and
modem</p>

<p class=MsoNormal style='margin-bottom:6.0pt'><i>Valid Values</i>: Any of the
following predefined values from Dpaddr.h.</p>

<table class=MsoNormalTable border=0 cellspacing=0 cellpadding=0
 style='border-collapse:collapse'>
 <tr>
  <td width=224 valign=top style='width:168.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNA_PARITY_NONE</p>
  </td>
  <td width=240 valign=top style='width:2.5in;padding:0in 0in 0in 0in'>
  <p class=Tp>DPNA_PARITY_MARK</p>
  </td>
 </tr>
 <tr>
  <td width=224 valign=top style='width:168.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNA_PARITY_EVEN</p>
  </td>
  <td width=240 valign=top style='width:2.5in;padding:0in 0in 0in 0in'>
  <p class=Tp>DPNA_PARITY_SPACE</p>
  </td>
 </tr>
 <tr>
  <td width=224 valign=top style='width:168.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNA_PARITY_ODD</p>
  </td>
  <td width=240 valign=top style='width:2.5in;padding:0in 0in 0in 0in'>
  <p class=Tp>&nbsp;</p>
  </td>
 </tr>
</table>

<p class=Tes>&nbsp;</p>

<h6 style='page-break-after:avoid'>Phone Number</h6>

<p class=MsoNormal style='margin-bottom:6.0pt'>A phone number</p>

<p class=MsoNormal style='margin-bottom:6.0pt'><i>Key Name:</i>
DPNA_KEY_PHONENUMBER</p>

<p class=MsoNormal style='margin-bottom:6.0pt'><i>Key String</i>:
&quot;phonenumber&quot;</p>

<p class=MsoNormal style='margin-bottom:6.0pt'><i>Data Type</i>: String</p>

<p class=MsoNormal style='margin-bottom:6.0pt'><i>Providers</i>: Modem</p>

<p class=MsoNormal style='margin-bottom:6.0pt'><i>Valid Values</i>: Any valid
phone number</p>

<h6 style='page-break-after:avoid'>Port</h6>

<p class=MsoNormal style='margin-bottom:6.0pt'>An optional port number</p>

<p class=MsoNormal style='margin-bottom:6.0pt'><i>Key Name:</i> DPNA_KEY_PORT</p>

<p class=MsoNormal style='margin-bottom:6.0pt'><i>Key String</i>:
&quot;port&quot;</p>

<p class=MsoNormal style='margin-bottom:6.0pt'><i>Data Type</i>: DWORD</p>

<p class=MsoNormal style='margin-bottom:6.0pt'><i>Providers</i>: IP and IPX</p>

<p class=MsoNormal style='margin-bottom:6.0pt'><i>Valid Values</i>: Any 16-bit
integer. Only the lower 16 bits of the value are valid. If you do not specify a
port, DirectPlay will choose one for you.</p>

<h6 style='page-break-after:avoid'>Program</h6>

<p class=MsoNormal style='margin-bottom:6.0pt'>An optional application GUID</p>

<p class=MsoNormal style='margin-bottom:6.0pt'><i>Key Name:</i>
DPNA_KEY_PROGRAM</p>

<p class=MsoNormal style='margin-bottom:6.0pt'><i>Key String</i>:
&quot;program&quot;</p>

<p class=MsoNormal style='margin-bottom:6.0pt'><i>Data Type</i>: GUID</p>

<p class=MsoNormal style='margin-bottom:6.0pt'><i>Providers</i>: All</p>

<p class=MsoNormal style='margin-bottom:6.0pt'><i>Valid Values</i>: Any valid
application GUID</p>

<h6 style='page-break-after:avoid'>Provider</h6>

<p class=MsoNormal style='margin-bottom:6.0pt'>A GUID that identifies the
Microsoft<span style='font-size:7.0pt'>�</span> DirectPlay<span
style='font-size:7.0pt'>�</span> service provider that will be used</p>

<p class=MsoNormal style='margin-bottom:6.0pt'><i>Key Name:</i>
DPNA_KEY_PROVIDER</p>

<p class=MsoNormal style='margin-bottom:6.0pt'><i>Key String</i>:
&quot;provider&quot;</p>

<p class=MsoNormal style='margin-bottom:6.0pt'><i>Data Type</i>: GUID</p>

<p class=MsoNormal style='margin-bottom:6.0pt'><i>Providers</i>: All.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'><i>Valid Values</i>: Any valid
service provider GUID </p>

<h6 style='page-break-after:avoid'>Stop Bits</h6>

<p class=MsoNormal style='margin-bottom:6.0pt'>The number of stop bits</p>

<p class=MsoNormal style='margin-bottom:6.0pt'><i>Key Name:</i>
DPNA_KEY_STOPBITS</p>

<p class=MsoNormal style='margin-bottom:6.0pt'><i>Key String</i>:
&quot;stopbits&quot;</p>

<p class=MsoNormal style='margin-bottom:6.0pt'><i>Data Type</i>: String</p>

<p class=MsoNormal style='margin-bottom:6.0pt'><i>Providers</i>: Serial and
modem</p>

<p class=MsoNormal style='margin-bottom:6.0pt'><i>Valid Values</i>: Any of the
following predefined values from Dpaddr.h.</p>

<table class=MsoNormalTable border=0 cellspacing=0 cellpadding=0
 style='border-collapse:collapse'>
 <tr>
  <td width=224 valign=top style='width:168.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNA_STOP_BITS_ONE</p>
  </td>
  <td width=240 valign=top style='width:2.5in;padding:0in 0in 0in 0in'>
  <p class=Tp>DPNA_STOP_BITS_TWO</p>
  </td>
 </tr>
 <tr>
  <td width=224 valign=top style='width:168.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNA_STOP_BITS_ONE_FIVE</p>
  </td>
  <td width=240 valign=top style='width:2.5in;padding:0in 0in 0in 0in'>
  <p class=Tp>&nbsp;</p>
  </td>
 </tr>
</table>

<p class=Tes>&nbsp;</p>

<h5 style='page-break-after:avoid'>Data Value Summary</h5>

<p class=MsoNormal style='margin-bottom:6.0pt'>The following two tables outline
the standard data values, and they indicate which values are used by each type
service provider for both host and device addresses.</p>

<h6 style='page-break-after:avoid'>Host Addresses</h6>

<table class=MsoNormalTable border=0 cellspacing=0 cellpadding=0
 style='border-collapse:collapse'>
 <tr>
  <td width=84 valign=top style='width:63.0pt;padding:0in 0in 0in 0in'>
  <p class=Thf>&nbsp;</p>
  </td>
  <td width=95 valign=top style='width:71.25pt;padding:0in 0in 0in 0in'>
  <p class=Th>IP</p>
  </td>
  <td width=95 valign=top style='width:71.25pt;padding:0in 0in 0in 0in'>
  <p class=Th>IPX</p>
  </td>
  <td width=95 valign=top style='width:71.25pt;padding:0in 0in 0in 0in'>
  <p class=Th>Serial</p>
  </td>
  <td width=95 valign=top style='width:71.25pt;padding:0in 0in 0in 0in'>
  <p class=Th>Modem</p>
  </td>
 </tr>
 <tr>
  <td width=464 colspan=5 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tr><span style='font-family:"Times New Roman",serif'>&nbsp;</span></p>
  </td>
 </tr>
 <tr>
  <td width=84 valign=top style='width:63.0pt;padding:0in 0in 0in 0in'>
  <p class=Tp>Application Instance</p>
  </td>
  <td width=95 valign=top style='width:71.25pt;padding:0in 0in 0in 0in'>
  <p class=Tp>Optional</p>
  </td>
  <td width=95 valign=top style='width:71.25pt;padding:0in 0in 0in 0in'>
  <p class=Tp>Optional</p>
  </td>
  <td width=95 valign=top style='width:71.25pt;padding:0in 0in 0in 0in'>
  <p class=Tp>Optional</p>
  </td>
  <td width=95 valign=top style='width:71.25pt;padding:0in 0in 0in 0in'>
  <p class=Tp>Optional</p>
  </td>
 </tr>
 <tr>
  <td width=84 valign=top style='width:63.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>Baud</p>
  </td>
  <td width=95 valign=top style='width:71.25pt;padding:0in 0in 0in 0in'>
  <p class=Tp>Not used</p>
  </td>
  <td width=95 valign=top style='width:71.25pt;padding:0in 0in 0in 0in'>
  <p class=Tp>Not used</p>
  </td>
  <td width=95 valign=top style='width:71.25pt;padding:0in 0in 0in 0in'>
  <p class=Tp>Required</p>
  </td>
  <td width=95 valign=top style='width:71.25pt;padding:0in 0in 0in 0in'>
  <p class=Tp>&nbsp;</p>
  </td>
 </tr>
 <tr>
  <td width=84 valign=top style='width:63.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>Device</p>
  </td>
  <td width=95 valign=top style='width:71.25pt;padding:0in 0in 0in 0in'>
  <p class=Tp>Not used</p>
  </td>
  <td width=95 valign=top style='width:71.25pt;padding:0in 0in 0in 0in'>
  <p class=Tp>Optional</p>
  </td>
  <td width=95 valign=top style='width:71.25pt;padding:0in 0in 0in 0in'>
  <p class=Tp>Required</p>
  </td>
  <td width=95 valign=top style='width:71.25pt;padding:0in 0in 0in 0in'>
  <p class=Tp>Required</p>
  </td>
 </tr>
 <tr>
  <td width=84 valign=top style='width:63.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>Flow Control</p>
  </td>
  <td width=95 valign=top style='width:71.25pt;padding:0in 0in 0in 0in'>
  <p class=Tp>Not used</p>
  </td>
  <td width=95 valign=top style='width:71.25pt;padding:0in 0in 0in 0in'>
  <p class=Tp>Not used</p>
  </td>
  <td width=95 valign=top style='width:71.25pt;padding:0in 0in 0in 0in'>
  <p class=Tp>Required</p>
  </td>
  <td width=95 valign=top style='width:71.25pt;padding:0in 0in 0in 0in'>
  <p class=Tp>&nbsp;</p>
  </td>
 </tr>
 <tr>
  <td width=84 valign=top style='width:63.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>Host Name</p>
  </td>
  <td width=95 valign=top style='width:71.25pt;padding:0in 0in 0in 0in'>
  <p class=Tp>Required</p>
  </td>
  <td width=95 valign=top style='width:71.25pt;padding:0in 0in 0in 0in'>
  <p class=Tp>Required</p>
  </td>
  <td width=95 valign=top style='width:71.25pt;padding:0in 0in 0in 0in'>
  <p class=Tp>Optional</p>
  </td>
  <td width=95 valign=top style='width:71.25pt;padding:0in 0in 0in 0in'>
  <p class=Tp>Optional</p>
  </td>
 </tr>
 <tr>
  <td width=84 valign=top style='width:63.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>Parity</p>
  </td>
  <td width=95 valign=top style='width:71.25pt;padding:0in 0in 0in 0in'>
  <p class=Tp>Not used</p>
  </td>
  <td width=95 valign=top style='width:71.25pt;padding:0in 0in 0in 0in'>
  <p class=Tp>Not used</p>
  </td>
  <td width=95 valign=top style='width:71.25pt;padding:0in 0in 0in 0in'>
  <p class=Tp>Required</p>
  </td>
  <td width=95 valign=top style='width:71.25pt;padding:0in 0in 0in 0in'>
  <p class=Tp>&nbsp;</p>
  </td>
 </tr>
 <tr>
  <td width=84 valign=top style='width:63.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>Phone Number</p>
  </td>
  <td width=95 valign=top style='width:71.25pt;padding:0in 0in 0in 0in'>
  <p class=Tp>Not used</p>
  </td>
  <td width=95 valign=top style='width:71.25pt;padding:0in 0in 0in 0in'>
  <p class=Tp>Not used</p>
  </td>
  <td width=95 valign=top style='width:71.25pt;padding:0in 0in 0in 0in'>
  <p class=Tp>Not used</p>
  </td>
  <td width=95 valign=top style='width:71.25pt;padding:0in 0in 0in 0in'>
  <p class=Tp>Required</p>
  </td>
 </tr>
 <tr>
  <td width=84 valign=top style='width:63.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>Port</p>
  </td>
  <td width=95 valign=top style='width:71.25pt;padding:0in 0in 0in 0in'>
  <p class=Tp>Required</p>
  </td>
  <td width=95 valign=top style='width:71.25pt;padding:0in 0in 0in 0in'>
  <p class=Tp>Required</p>
  </td>
  <td width=95 valign=top style='width:71.25pt;padding:0in 0in 0in 0in'>
  <p class=Tp>Not used</p>
  </td>
  <td width=95 valign=top style='width:71.25pt;padding:0in 0in 0in 0in'>
  <p class=Tp>Not used</p>
  </td>
 </tr>
 <tr>
  <td width=84 valign=top style='width:63.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>Program</p>
  </td>
  <td width=95 valign=top style='width:71.25pt;padding:0in 0in 0in 0in'>
  <p class=Tp>Optional</p>
  </td>
  <td width=95 valign=top style='width:71.25pt;padding:0in 0in 0in 0in'>
  <p class=Tp>Optional</p>
  </td>
  <td width=95 valign=top style='width:71.25pt;padding:0in 0in 0in 0in'>
  <p class=Tp>Optional</p>
  </td>
  <td width=95 valign=top style='width:71.25pt;padding:0in 0in 0in 0in'>
  <p class=Tp>Optional</p>
  </td>
 </tr>
 <tr>
  <td width=84 valign=top style='width:63.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>Provider</p>
  </td>
  <td width=95 valign=top style='width:71.25pt;padding:0in 0in 0in 0in'>
  <p class=Tp>Required</p>
  </td>
  <td width=95 valign=top style='width:71.25pt;padding:0in 0in 0in 0in'>
  <p class=Tp>Required</p>
  </td>
  <td width=95 valign=top style='width:71.25pt;padding:0in 0in 0in 0in'>
  <p class=Tp>Required</p>
  </td>
  <td width=95 valign=top style='width:71.25pt;padding:0in 0in 0in 0in'>
  <p class=Tp>Required</p>
  </td>
 </tr>
 <tr>
  <td width=84 valign=top style='width:63.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>Stop Bits</p>
  </td>
  <td width=95 valign=top style='width:71.25pt;padding:0in 0in 0in 0in'>
  <p class=Tp>Not used</p>
  </td>
  <td width=95 valign=top style='width:71.25pt;padding:0in 0in 0in 0in'>
  <p class=Tp>Not used</p>
  </td>
  <td width=95 valign=top style='width:71.25pt;padding:0in 0in 0in 0in'>
  <p class=Tp>Required</p>
  </td>
  <td width=95 valign=top style='width:71.25pt;padding:0in 0in 0in 0in'>
  <p class=Tp>&nbsp;</p>
  </td>
 </tr>
</table>

<p class=Teh>&nbsp;</p>

<h6 style='page-break-after:avoid'>Device Addresses</h6>

<table class=MsoNormalTable border=0 cellspacing=0 cellpadding=0
 style='border-collapse:collapse'>
 <tr>
  <td width=80 valign=top style='width:60.0pt;padding:0in 0in 0in 0in'>
  <p class=Thf>&nbsp;</p>
  </td>
  <td width=96 valign=top style='width:1.0in;padding:0in 0in 0in 0in'>
  <p class=Th>IP</p>
  </td>
  <td width=96 valign=top style='width:1.0in;padding:0in 0in 0in 0in'>
  <p class=Th>IPX</p>
  </td>
  <td width=96 valign=top style='width:1.0in;padding:0in 0in 0in 0in'>
  <p class=Th>Serial</p>
  </td>
  <td width=96 valign=top style='width:1.0in;padding:0in 0in 0in 0in'>
  <p class=Th>Modem</p>
  </td>
 </tr>
 <tr>
  <td width=464 colspan=5 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tr><span style='font-family:"Times New Roman",serif'>&nbsp;</span></p>
  </td>
 </tr>
 <tr>
  <td width=80 valign=top style='width:60.0pt;padding:0in 0in 0in 0in'>
  <p class=Tp>Application Instance</p>
  </td>
  <td width=96 valign=top style='width:1.0in;padding:0in 0in 0in 0in'>
  <p class=Tp>Optional</p>
  </td>
  <td width=96 valign=top style='width:1.0in;padding:0in 0in 0in 0in'>
  <p class=Tp>Optional</p>
  </td>
  <td width=96 valign=top style='width:1.0in;padding:0in 0in 0in 0in'>
  <p class=Tp>Optional</p>
  </td>
  <td width=96 valign=top style='width:1.0in;padding:0in 0in 0in 0in'>
  <p class=Tp>Optional</p>
  </td>
 </tr>
 <tr>
  <td width=80 valign=top style='width:60.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>Baud</p>
  </td>
  <td width=96 valign=top style='width:1.0in;padding:0in 0in 0in 0in'>
  <p class=Tp>Not used</p>
  </td>
  <td width=96 valign=top style='width:1.0in;padding:0in 0in 0in 0in'>
  <p class=Tp>Not used</p>
  </td>
  <td width=96 valign=top style='width:1.0in;padding:0in 0in 0in 0in'>
  <p class=Tp>Required</p>
  </td>
  <td width=96 valign=top style='width:1.0in;padding:0in 0in 0in 0in'>
  <p class=Tp>Not used</p>
  </td>
 </tr>
 <tr>
  <td width=80 valign=top style='width:60.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>Flow Control</p>
  </td>
  <td width=96 valign=top style='width:1.0in;padding:0in 0in 0in 0in'>
  <p class=Tp>Not used</p>
  </td>
  <td width=96 valign=top style='width:1.0in;padding:0in 0in 0in 0in'>
  <p class=Tp>Not used</p>
  </td>
  <td width=96 valign=top style='width:1.0in;padding:0in 0in 0in 0in'>
  <p class=Tp>Required</p>
  </td>
  <td width=96 valign=top style='width:1.0in;padding:0in 0in 0in 0in'>
  <p class=Tp>Not used</p>
  </td>
 </tr>
 <tr>
  <td width=80 valign=top style='width:60.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>Host Name</p>
  </td>
  <td width=96 valign=top style='width:1.0in;padding:0in 0in 0in 0in'>
  <p class=Tp>Optional</p>
  </td>
  <td width=96 valign=top style='width:1.0in;padding:0in 0in 0in 0in'>
  <p class=Tp>Optional</p>
  </td>
  <td width=96 valign=top style='width:1.0in;padding:0in 0in 0in 0in'>
  <p class=Tp>Optional</p>
  </td>
  <td width=96 valign=top style='width:1.0in;padding:0in 0in 0in 0in'>
  <p class=Tp>Optional</p>
  </td>
 </tr>
 <tr>
  <td width=80 valign=top style='width:60.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>Device</p>
  </td>
  <td width=96 valign=top style='width:1.0in;padding:0in 0in 0in 0in'>
  <p class=Tp>Optional</p>
  </td>
  <td width=96 valign=top style='width:1.0in;padding:0in 0in 0in 0in'>
  <p class=Tp>Required</p>
  </td>
  <td width=96 valign=top style='width:1.0in;padding:0in 0in 0in 0in'>
  <p class=Tp>Required</p>
  </td>
  <td width=96 valign=top style='width:1.0in;padding:0in 0in 0in 0in'>
  <p class=Tp>Required</p>
  </td>
 </tr>
 <tr>
  <td width=80 valign=top style='width:60.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>Parity</p>
  </td>
  <td width=96 valign=top style='width:1.0in;padding:0in 0in 0in 0in'>
  <p class=Tp>Not used</p>
  </td>
  <td width=96 valign=top style='width:1.0in;padding:0in 0in 0in 0in'>
  <p class=Tp>Not used</p>
  </td>
  <td width=96 valign=top style='width:1.0in;padding:0in 0in 0in 0in'>
  <p class=Tp>Required</p>
  </td>
  <td width=96 valign=top style='width:1.0in;padding:0in 0in 0in 0in'>
  <p class=Tp>Not used</p>
  </td>
 </tr>
 <tr>
  <td width=80 valign=top style='width:60.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>Phone Number</p>
  </td>
  <td width=96 valign=top style='width:1.0in;padding:0in 0in 0in 0in'>
  <p class=Tp>Not used</p>
  </td>
  <td width=96 valign=top style='width:1.0in;padding:0in 0in 0in 0in'>
  <p class=Tp>Not used</p>
  </td>
  <td width=96 valign=top style='width:1.0in;padding:0in 0in 0in 0in'>
  <p class=Tp>Not used</p>
  </td>
  <td width=96 valign=top style='width:1.0in;padding:0in 0in 0in 0in'>
  <p class=Tp>Not used</p>
  </td>
 </tr>
 <tr>
  <td width=80 valign=top style='width:60.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>Port</p>
  </td>
  <td width=96 valign=top style='width:1.0in;padding:0in 0in 0in 0in'>
  <p class=Tp>Optional</p>
  </td>
  <td width=96 valign=top style='width:1.0in;padding:0in 0in 0in 0in'>
  <p class=Tp>Required</p>
  </td>
  <td width=96 valign=top style='width:1.0in;padding:0in 0in 0in 0in'>
  <p class=Tp>Not used</p>
  </td>
  <td width=96 valign=top style='width:1.0in;padding:0in 0in 0in 0in'>
  <p class=Tp>Not used</p>
  </td>
 </tr>
 <tr>
  <td width=80 valign=top style='width:60.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>Program</p>
  </td>
  <td width=96 valign=top style='width:1.0in;padding:0in 0in 0in 0in'>
  <p class=Tp>Optional</p>
  </td>
  <td width=96 valign=top style='width:1.0in;padding:0in 0in 0in 0in'>
  <p class=Tp>Optional</p>
  </td>
  <td width=96 valign=top style='width:1.0in;padding:0in 0in 0in 0in'>
  <p class=Tp>Optional</p>
  </td>
  <td width=96 valign=top style='width:1.0in;padding:0in 0in 0in 0in'>
  <p class=Tp>Optional</p>
  </td>
 </tr>
 <tr>
  <td width=80 valign=top style='width:60.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>Provider</p>
  </td>
  <td width=96 valign=top style='width:1.0in;padding:0in 0in 0in 0in'>
  <p class=Tp>Required</p>
  </td>
  <td width=96 valign=top style='width:1.0in;padding:0in 0in 0in 0in'>
  <p class=Tp>Required</p>
  </td>
  <td width=96 valign=top style='width:1.0in;padding:0in 0in 0in 0in'>
  <p class=Tp>Required</p>
  </td>
  <td width=96 valign=top style='width:1.0in;padding:0in 0in 0in 0in'>
  <p class=Tp>Required</p>
  </td>
 </tr>
 <tr>
  <td width=80 valign=top style='width:60.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>Stop Bits</p>
  </td>
  <td width=96 valign=top style='width:1.0in;padding:0in 0in 0in 0in'>
  <p class=Tp>Not used</p>
  </td>
  <td width=96 valign=top style='width:1.0in;padding:0in 0in 0in 0in'>
  <p class=Tp>Not used</p>
  </td>
  <td width=96 valign=top style='width:1.0in;padding:0in 0in 0in 0in'>
  <p class=Tp>Required</p>
  </td>
  <td width=96 valign=top style='width:1.0in;padding:0in 0in 0in 0in'>
  <p class=Tp>Not used</p>
  </td>
 </tr>
</table>

<p class=Teh>&nbsp;</p>

<h5 style='page-break-after:avoid'>Sample URLs</h5>

<p class=MsoNormal style='margin-bottom:6.0pt'>The following sample URLs
illustrate what a Microsoft<span style='font-size:7.0pt'>�</span> DirectPlay<span
style='font-size:7.0pt'>�</span> URL might look like for the four standard
service providers.</p>

<h6 style='page-break-after:avoid'>Local IP Address</h6>

<p class=Ex>x-directplay:/provider=%7BEBFE7BA0-628D-11D2-AE0F-006097B01411%7D;device=%7BIP
ADAPTER GUID%7D;port=0000230034#IPUserData</p>

<p class=Ex>&nbsp;</p>

<h6 style='page-break-after:avoid'>Local IPX Address</h6>

<p class=Ex>x-directplay:/provider=%7B53934290-628D-11D2-AE0F-006097B01411%7D;device=%7BIPX
ADAPTER GUID%7D;port=00230#IPXUserData </p>

<p class=Ex>&nbsp;</p>

<h6 style='page-break-after:avoid'>Local Serial Address</h6>

<p class=Ex>x-directplay:/provider=%7B743B5D60-628D-11D2-AE0F-006097B01411%7D;device=%7BCOM
PORT
GUID%7D;baud=57600;stopbits=1;parity=NONE;flowcontrol=RTSDTR#SerialUserData</p>

<p class=Ex>&nbsp;</p>

<h6 style='page-break-after:avoid'>Remote Modem Address</h6>

<p class=Ex>x-directplay:/provider=%7B6D4A3650-628D-11D2-AE0F-006097B01411%7D;device=%7BMODEM
DEVICE GUID%7D;phonenumber=555-1212#ModemUserData</p>

<p class=Ex>&nbsp;</p>

<h4 style='page-break-after:avoid'>Handling Addresses</h4>

<p class=MsoNormal style='margin-bottom:6.0pt'>If you call the <b>Host</b>, <b>EnumHosts</b>,
or <b>Connect</b> methods exposed by the <b>IDirectPlay8Peer</b>, <b>IDirectPlay8Client</b>,
or <b>IDirectPlay8Server</b> you must pass address objects as parameters. If
Microsoft<span style='font-size:7.0pt'>�</span> DirectPlay<span
style='font-size:7.0pt'>�</span> does not have sufficient address information,
the method that you called will fail, and it will return DPNERR_ADDRESSING.
However, it is not necessary to have all the information in the address object
at the time you call the method.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>All address objects must have
the service provider GUID set. However, it is possible to omit other data
values.</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� You can omit the device if the
service provider supports all adapters.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� You can omit the port number for
IP and IPX service providers for the <b>Host</b>, <b>EnumHosts</b>, and<b>
Connect</b> methods. DirectPlay will assign a port number. This number may
vary.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� If you set the
OKTOQUERYFORADDRESSING flag, the service provider can display a dialog box
asking the user for the information needed to complete the address. If the user
does not supply sufficient information, the method will fail. If the
OKTOQUERYFORADDRESSING flag is not set, no dialog box will be displayed. If the
address you pass to the method is insufficient, the method will fail. In the
last two cases, the error value that is returned will be DPNERR_ADDRESSING.</span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'>There are two important issues
for IP and IPX service providers that you need to be aware of. Failing to
handle them properly may cause your application to fail.</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� If you set the
NOBROADCASTFALLBACK flag when you call an enumeration method, you must supply a
hostname. If you do not do so, the method will fail and return
DPNERR_ADDRESSING.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� If you do not specify a port, do
not assume that DirectPlay will always choose the same port number. The only
way to be certain of the port number is to specify it in your address. If you
do not specify a port number, you must retrieve the actual value later, after
the command is in progress.</span></p>

<h4 style='page-break-after:avoid'>DirectPlay Address Objects</h4>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>Microsoft<span style='font-size:
7.0pt'>�</span> DirectPlay<span style='font-size:7.0pt'>�</span> does not
handle URL strings directly. Instead, the string must be encapsulated in a
DirectPlay address object (CLSID_DirectPlayAddress). This object exposes the <b>IDirectPlay8Address</b>
interface that enables you to insert URL information into, or extract it from,
the address object.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>To create DirectPlay address,
you must call <b>CoCreateInstance</b> to create a DirectPlay address object.
You can then define the address in one of two ways:</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Create the URL string directly.
Then use either <b>IDirectPlay8Address::BuildFromURLA</b> or <b>IDirectPlay8Address::BuildFromURLW</b>
to insert the complete string.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Use <b>IDirectPlay8Address</b>
methods to insert the various pieces of data that make up the string directly
into the object.</span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'>When you receive an address
object, you have a similar pair of options.</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Extract the entire URL string
with either <b>IDirectPlay8Address::GetURLA</b> or <b>IDirectPlay8Address::GetURLW</b>.
Then parse the string and extract the needed information</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Use other <b>IDirectPlay8Address</b>
methods to extract the particular data you are interested in from the address
object.</span></p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[Visual Basic]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>Microsoft<span style='font-size:
7.0pt'>�</span> DirectPlay<span style='font-size:7.0pt'>�</span> does not
handle URL strings directly. Instead, the string must be encapsulated in a <b>DirectPlay8Address</b>
object. This object exposes a number of methods that enable you to insert URL
information into, or extract it from, the object.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>To create DirectPlay address,
you must first create a <b>DirectPlay8Address</b> object. You can then define
the address in one of two ways:</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Create the URL string directly.
Then use <b>DirectPlay8Address.BuildFromURL</b> to insert the complete string.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Use other <b>DirectPlay8Address</b>
methods to insert the various pieces of data that make up the string directly
into the object.</span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'>When you receive an address
object, you have a similar pair of options.</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Extract the entire URL string
with <b>DirectPlay8Address.GetURL</b>. Then parse the string and extract the
needed information</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Use other <b>DirectPlay8Address</b>
methods to extract the particular data you are interested in from the address
object.</span></p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<h3 style='page-break-after:avoid'>DirectPlay Protocol</h3>

<p class=MsoNormal style='margin-bottom:6.0pt'>Multiplayer games require
efficient and flexible network messaging services for optimal performance. The
Microsoft<span style='font-size:7.0pt'>�</span> DirectPlay<span
style='font-size:7.0pt'>�</span> protocol is a transport-layer messaging
protocol that is used for all DirectPlay messaging. The protocol has been
substantially reworked for DirectPlay 8.0. It provides your application with
the messaging support it needs to make everything run smoothly. The DirectPlay
protocol includes the following messaging support.</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Reliable and unreliable delivery
of messages</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Sequential and non-sequential
delivery of messages</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Message fragmentation and
reassembly</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Congestion control</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Send prioritization</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Message timeouts</span></p>

<p class=Ns><span style='font-family:"Times New Roman",serif'>&nbsp;</span></p>

<p class=Nh>Note</p>

<p class=Np1>With previous versions of DirectPlay, the DirectPlay protocol was
optional, and had to be specified explicitly. With DirectPlay 8.0, this
protocol is used for all DirectPlay messaging.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>This document provides a general
description of how the DirectX protocol works, and how you can use it in your
application.</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� <span style='position:relative;
top:-.5pt'>Basic Message Handling</span></span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Message Categories</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Congestion Control</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Send Prioritization</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Monitoring Messaging Statistics</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Monitoring the Pending Message
Queues</span></p>

<h4 style='page-break-after:avoid'>Basic Message Handling</h4>

<p class=MsoNormal style='margin-bottom:6.0pt'>A message, as the term is used
in this document, is a block of data that needs to be sent to another computer.
A network protocol creates a <i>packet</i> by adding some bits to the data
block that hold information such as the target's network address. This packet
is the basic unit of network data. When the target receives the packet, the
target's network protocol removes the extra bits and passes the data block to
the receiving application.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Although similar in usage, the
terms <i>message</i> and <i>packet</i> are not strictly interchangeable. This
document uses the term <i>message</i> to refer to the unit of information that
is passed to and received from the Microsoft<span style='font-size:7.0pt'>�</span>
DirectPlay<span style='font-size:7.0pt'>�</span> API. <i>Packet</i> refers to
the unit of information handled by the network. DirectPlay handles packets
internally. With rare exceptions, DirectPlay applications need to deal only
with messages.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>The primary reason for the
distinction between <i>message</i> and <i>packet</i> is that networks generally
limit the maximum size of the packets they handle. This size is referred to as
a Maximum Transmission Unit (MTR). If a message is small, it is sent in a
single packet and the two terms are effectively synonymous. However, large
messages might need to be fragmented into two or more packets and then be
reassembled by the receiver. The DirectPlay protocol automatically handles
fragmentation and reassembly of messages as needed. As far as your application
is concerned, you send a message, and the target receives it.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<p class=Ns><span style='font-family:"Times New Roman",serif'>&nbsp;</span></p>

<p class=Nh>Note</p>

<p class=Np1>DirectPlay delivers messages of any size. However, the more
packets that are required for a single message, the greater the odds that one
or more packets will be lost and have to be retransmitted. Messages that are
large enough to require fragmentation and reassembly thus typically have more
network latency than single-packet messages. If you need to keep network
latency to a minimum, avoid sending large messages, especially on lossy
networks. You can determine the maximum size that your connection can accommodate
in a single packet by calling the <b>GetSPCaps</b> method exposed by the <b>IDirectPlay8Peer</b>,
<b>IDirectPlay8Client</b>, and <b>IDirectPlay8Server</b> interfaces.</p>

<p class=Ne>&nbsp;</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[Visual Basic]</p>

</div>

<p class=Ns><span style='font-family:"Times New Roman",serif'>&nbsp;</span></p>

<p class=Nh>Note</p>

<p class=Np1>DirectPlay delivers messages of any size. However, the more
packets that are required for a single message, the greater the odds that one
or more packets will be lost and have to be retransmitted. Messages that are
large enough to require fragmentation and reassembly thus typically have more
network latency than single-packet messages. If you need to keep network
latency to a minimum, avoid sending large messages, especially on lossy
networks. You can determine the maximum size that your connection can accommodate
in a single packet by calling the <b>GetSPCaps</b> method exposed by the <b>DirectPlay8Peer</b>,
<b>DirectPlay8Client</b>, and <b>DirectPlay8Server</b> interfaces.</p>

<p class=Ne>&nbsp;</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<h4 style='page-break-after:avoid'>Message Categories</h4>

<p class=MsoNormal style='margin-bottom:6.0pt'>The Microsoft<span
style='font-size:7.0pt'>�</span> DirectPlay<span style='font-size:7.0pt'>�</span>
protocol is designed to handle the following two basic types of network
messaging.</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� <i>Reliable</i> versus <i>unreliable</i>
messaging determines whether messages are guaranteed to be delivered to the
target application.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� <i>Non-sequential</i> versus <i>sequential</i>
messaging determines whether messages are received by the target application in
the same order they are sent.</span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Games use messaging for a
variety of purposes, each with different demands. To support this range of
messaging needs, the DirectPlay protocol enables you to designate a message as
belonging to one of four categories:</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Reliable and sequential</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Unreliable and sequential</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Reliable and non-sequential</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Unreliable and non-sequential</span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'>The DirectPlay protocol enables
you to optimize your messaging strategy by assigning categories on a
message-by-message basis.</p>

<h5 style='page-break-after:avoid'>Reliable and Unreliable Messaging</h5>

<p class=MsoNormal style='margin-bottom:6.0pt'>Messages are sometimes lost in
transit. <i>Reliable</i> messaging provides a guarantee that the target will
receive every message. This type of messaging is required when data loss cannot
be tolerated. Most reliable messaging schemes require the target to acknowledge
receipt of each message. If the sender does not receive an acknowledgment
within a specified timeout period, it resends the message. This process
typically continues until the sender receives an acknowledgment, confirming
that the message has arrived.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>The DirectPlay protocol imposes
a limit on the number of resend attempts. If no acknowledgment is received
after a reasonable number of attempts, DirectPlay assumes that the connection
has been lost, and closes it.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Unreliable messaging is the
simplest form of network communication. It might be faster than reliable
messaging because there is no guarantee that the message will be delivered to
the target. The sender transmits the message. If the target does not receive
the message, the sender will not transmit the message again, and the packet is
lost.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Unreliable messaging is used
primarily when speed or bandwidth is more important than an occasional lost
message. For example, high-bandwidth streaming media applications often use
unreliable messaging. They cannot afford to take up bandwidth with acknowledgments
and retransmissions, nor can they wait for a lost message to be retransmitted.
An occasional lost message normally has only a minor impact on quality, so it
can be ignored.</p>

<h5 style='page-break-after:avoid'>Sequential and Non-Sequential Messaging</h5>

<p class=MsoNormal style='margin-bottom:6.0pt'>Messages leave the sender in a
particular sequence. However, there is no guarantee that messages will arrive
at the target's computer in the same order that they are sent. For example, if
a message is lost and must be retransmitted, that message will typically arrive
later than messages that followed it in the original sequence.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Sequential messaging uses
sequencing information embedded in the message to ensure that the messages are
presented to the target application in the correct order. This type of
messaging is required when the target application must receive messages in the
correct order. Out-of-order messages are buffered until the missing messages
arrive.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Non-sequential messaging
presents the received messages to the target as soon as they arrive at the
target computer, regardless of the order in which they were sent. Because there
is no need to wait for a missing packet, applications often use non-sequential
messaging when speed is more important than an occasional out-of-order message.
The out-of-order message is ignored.</p>

<h5 style='page-break-after:avoid'>Choosing the Best Message Category</h5>

<p class=MsoNormal style='margin-bottom:6.0pt'>Choosing the best category for
messages is a core issue for multiplayer game developers. While DirectPlay
provides the tools to manage your messaging, the choice of a message category
ultimately depends on the semantic content of the message and the nature of the
game.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>The following are general
guidelines for choosing the best message category.</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Use non-guaranteed messaging
whenever the content permits. For example, your game might send frequent
player-location updates. Each update is independent, and it supersedes any
previous updates. If an update is lost, the next update is sufficient to
maintain the player's game state. A lost and retransmitted message might arrive
later than the subsequent update message.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Use guaranteed messaging when
data loss cannot be tolerated. For example, a text-based chat feature depends
on every character being delivered to its target.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Use sequential messaging when
the order of the messages is important. For example, streaming media typically
uses sequential-unreliable messaging. An occasional dropped message can be
tolerated, but an out-of-order message would cause problems.</span></p>

<h4 style='page-break-after:avoid'>Congestion Control</h4>

<p class=MsoNormal style='margin-bottom:6.0pt'>In an ideal world, your game can
send messages as often as it needs to. They arrive at the target immediately
and are processed instantaneously. If all of the computers in your game have
ample processing power and are connected by a lightly used high-bandwidth
network link, you might approach this ideal situation. You can then send
messages as often as you like. However, a number of factors can create <i>congestion</i>
and cause messaging to work more slowly than this ideal:</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Network latency. Even under
ideal conditions, messages take a finite time to traverse the network from
sender to target, especially over the Internet. There might be further delays
for acknowledgments, retransmission of lost packets, or reassembly of
out-of-order packets.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Network bandwidth. The network
bandwidth controls the rate at which a message can be sent or received by a
computer. Network links have a wide range of bandwidths, and even
high-bandwidth networks might be slowed by high traffic levels. If one or more
of your players has a low-bandwidth connection, they will be able to send and
receive messages only at a limited rate.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Processing speed. Even if
network bandwidth is high and latency low, the target application still needs
some time to process a received message. If one or more of the players in a
session is using a relatively slow computer, the rate at which they can process
received messages might be below the rate at which messages can be sent.</span></p>

<h5 style='page-break-after:avoid'>Message Throttling</h5>

<p class=MsoNormal style='margin-bottom:6.0pt'>If there is no control over the
rate at which messages are sent, a target can be flooded by more messages than
it can handle. To prevent this situation, the Microsoft<span style='font-size:
7.0pt'>�</span> DirectPlay<span style='font-size:7.0pt'>�</span> protocol <i>throttles</i>
the rate at which messages are sent. The net effect of throttling is that the
rate at which messages are sent is controlled by the rate at which the target
can handle them. </p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Throttling is implemented with a
<i>sliding window</i> mechanism. The sliding window is basically a queue with a
limited number of slots that holds messages that have been sent but not yet
received. All outgoing messages are placed in this queue, regardless of their
category. Once the sent-message queue is full, it accepts no more outgoing
messages until one of the messages in the queue has been received.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>For optimal performance, the
size of the sliding window must be matched to current network conditions. The
DirectPlay protocol automatically monitors such factors as the number of
messages and the total number of bytes in the sent-message queue. This information
is then used to dynamically adjust the size of the sliding window to optimize
messaging for the current network conditions. </p>

<h5 style='page-break-after:avoid'>Connection Checking</h5>

<p class=MsoNormal style='margin-bottom:6.0pt'>If there is no activity on a
link, the DirectPlay protocol periodically tests the connection by sending an
empty reliable packet. If no acknowledgment is received from the target after a
reasonable number of attempts, DirectPlay concludes that the link has been
disconnected. </p>

<h4 style='page-break-after:avoid'>Send Prioritization</h4>

<p class=MsoNormal style='margin-bottom:6.0pt'>Messages often vary widely in
importance. Some are time-critical, and must be delivered as quickly as
possible. Others can be delayed if necessary, or possibly not sent at all. One
issue with congestion control algorithms is that an application might create
messages faster than they can be sent. Unsent messages must then be held in a
queue until an outgoing slot opens up. If all unsent messages are held in a
single pending-message queue, high priority messages might be blocked while
waiting for lower priority messages to be sent first.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>The Microsoft<span
style='font-size:7.0pt'>�</span> DirectPlay<span style='font-size:7.0pt'>�</span>
protocol solves this problem by having three pending message queues: low,
medium, and high priority. When a slot opens up in the sent-message queue, the
protocol selects the next message to be sent as follows:</p>

<p class=Ln1 style='margin-left:23.4pt'><span style='font-family:"Arial",sans-serif'>1.
<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp; </span></span>Send the
oldest message in the high-priority queue.</p>

<p class=Ln1 style='margin-left:23.4pt'><span style='font-family:"Arial",sans-serif'>2.
<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp; </span></span>If there
are no messages in the high-priority queue, send the oldest message in the
medium-priority queue.</p>

<p class=Ln1 style='margin-left:23.4pt'><span style='font-family:"Arial",sans-serif'>3.
<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp; </span></span>If there
are no messages in the medium-priority queue, send the oldest message in the
low-priority queue.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>This priority mechanism enables
you to get your time-critical messages out as quickly as possible, even though
other less important messages have already been submitted.</p>

<h5 style='page-break-after:avoid'>Send Timeouts</h5>

<p class=MsoNormal style='margin-bottom:6.0pt'>One of the consequences of
throttling is that messages might spend a relatively long amount of time in a
pending-message queue, especially if they are low priority. Some messages might
stay long enough to have been superseded by subsequent messages. These messages
are no longer relevant. For example, your application might periodically send
player-location update messages. Each update is independent of the others, and
supersedes any previous updates. If you have two player-location updates in the
pending message queue, only the most recent one needs to be sent.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>The DirectPlay protocol enables
you to handle the problem of outdated messages by adding an optional timeout
value to the message. If the message is still in a pending-message queue when
the timeout expires, the message will be canceled.</p>

<h5 style='page-break-after:avoid'>Disconnection</h5>

<p class=MsoNormal style='margin-bottom:6.0pt'>When an application sends a
disconnect message, the message is placed at the end of the low-priority
pending-message queue, and the protocol stops accepting outgoing messages. This
practice guarantees that all pending messages are sent before the link is
disconnected. The disconnect message is sent as a reliable sequential message
to guarantee that it arrives, but not before all other messages in the queue
have been delivered.</p>

<h4 style='page-break-after:avoid'>Monitoring Messaging Statistics</h4>

<p class=MsoNormal style='margin-bottom:6.0pt'>While the Microsoft<span
style='font-size:7.0pt'>�</span> DirectPlay<span style='font-size:7.0pt'>�</span>
protocol handles many aspects of messaging automatically, your application
should still monitor messaging behavior. For example, if you are consistently
sending messages faster than they can be delivered, you might need to modify
your messaging scheme.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>Because network conditions
change continuously, your application should periodically check the behavior of
the network and adjust its messaging scheme accordingly. To do so, call the <b>GetConnectionInfo</b>
method that is exposed by every DirectPlay 8.0 interface that supports
messaging. <b>GetConnectionInfo</b> returns a structure that contains a wide
variety of statistical information that you can use to refine your messaging
scheme, including the following:</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[Visual Basic]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>Because network conditions
change continuously, your application should periodically check the behavior of
the network and adjust its messaging scheme accordingly. To do so, call the <b>GetConnectionInfo</b>
method that is exposed by every DirectPlay 8.0 object that supports messaging. <b>GetConnectionInfo</b>
returns a type that contains a wide variety of statistical information that you
can use to refine your messaging scheme, including the following:</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Round trip latency</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Throughput</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Packets sent</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Packets received</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Packets resent</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Packets dropped</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Messages transmitted at
different priority levels</span></p>

<p class=Ns><span style='font-family:"Times New Roman",serif'>&nbsp;</span></p>

<p class=Nh>Note</p>

<p class=Np1>The messaging statistics are obtained by monitoring the actual
network traffic. If you call <b>GetConnectionInfo</b> immediately after you
initialize the connection, there will have been little time to collect data and
the statistics might be misleading.</p>

<h4 style='page-break-after:avoid'>Monitoring the Pending Message Queues</h4>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>You should monitor your pending
message queues to ensure that they do not become too large. The <b>IDirectPlay8Peer</b>,
<b>IDirectPlay8Client</b>, and <b>IDirectPlay8Server</b> interfaces all expose
a <b>GetSendQueueInfo</b> method that can be used to check the number of
messages and the number of bytes currently in the queue. By default, the method
returns the total for all three queues, but you can also obtain values for each
of the three priority levels.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[Visual Basic]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>You should monitor your pending
message queues to ensure that they do not become too large. The <b>DirectPlay8Peer</b>,
<b>DirectPlay8Client</b>, and <b>DirectPlay8Server</b> objects all expose a <b>GetSendQueueInfo</b>
method that can be used to check the number of messages and the number of bytes
currently in the queue. By default, the method returns the total for all three
queues, but you can also obtain values for each of the three priority levels.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<h3 style='page-break-after:avoid'>Optimizing Network Usage</h3>

<p class=MsoNormal style='margin-bottom:6.0pt'>Providing the best gaming
experience normally means sending updates and other information as rapidly as
possible without flooding the target with more messages than it can handle. The
Microsoft<span style='font-size:7.0pt'>�</span> DirectPlay<span
style='font-size:7.0pt'>�</span> protocol combined with asynchronous messaging
enables you to dynamically optimize your messaging strategy to provide your
users with the best possible game experience.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>The bulk of your messaging will
use the <b>IDirectPlay8Peer::SendTo</b>, <b>IDirectPlay8Client::Send</b>, or <b>IDirectPlay8Server::SendTo</b>
methods. These methods normally work asynchronously for all message categories.
They return immediately, and your message handler receives a <b>DPNMSG_SEND_COMPLETE</b>
message when the message is actually sent. You can choose to send messages
synchronously by setting the DPNSEND_SYNC flag. If you do so, the method will
block until the message is actually sent.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[Visual Basic]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>The bulk of your messaging will
use the <b>DirectPlay8Peer.SendTo</b>, <b>DirectPlay8Client.Send</b>, or <b>DirectPlay8Server.SendTo</b>
methods. These methods normally work asynchronously for all message categories.
They return immediately, and DirectPlay calls your message handler's <b>DirectPlay8Event.SendComplete</b>
method when the message is actually sent. </p>

<p class=MsoNormal style='margin-bottom:6.0pt'>You can choose to send messages
synchronously by setting the DPNSEND_SYNC flag. If you do so, the <b>Send/SendTo</b>
method will block until the message is actually sent.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>The DirectPlay protocol's
throttling mechanism guarantees that the client will not receive messages
faster than they can be handled. However, the throttling protocol does not
control how frequently you submit messages to the outgoing queue. You can easily
end up with a large backlog of messages in your unsent message queues. You can
avoid this situation by sending messages as infrequently as possible, but then
you might unnecessarily degrade the user's experience. An optimal messaging
strategy sends messages as fast as possible without exceeding the target's
ability to handle them.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>The following are tips for
optimizing your messaging strategy.</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Send most if not all of your
messages asynchronously. If you send a message synchronously, the method will
block until the throttling mechanism allows the message to be sent. </span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Monitor the pending message
queues and the network statistics. If there are few or no messages in the
queue, you can increase your transmission rate. If the queues are large or
growing rapidly, decrease your transmission rate and perhaps cancel some messages.
See the discussion of send timeouts in Send Prioritization for further
discussion.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Analyze the pending message
queues on a player-by-player basis. Some players might be able to receive
messages at a much higher rate than others. The bulk statistics might be
misleading. Consider using directed sends rather than group sends.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Choose the appropriate category
for each message. Reserve the categories with the highest overhead for the most
important messages.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Prioritize your messages, so
that the most important are assured of being sent promptly and not delayed by
relatively unimportant messages.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Do not let the pending message
queues grow too large. In addition to delaying the transmission of your
messages, a large number of pending messages might consume significant memory
resources.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Use the timeout feature of the <b>Send</b>
and <b>SendTo</b> methods to automatically clear outdated messages from the
pending message queue.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Minimize the amount of data per
message. It is usually better to send frequent small messages than a smaller
number of large messages.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Do not loop tightly when
checking the pending message queue. Doing so wastes CPU cycles. Instead, use a
sleep period based on how long it typically takes the queue to get down to the
level that it will be ready for another send.</span></p>

<h3 style='page-break-after:avoid'>Using the DirectX Protocol in an Application</h3>

<p class=MsoNormal style='margin-bottom:6.0pt'>This section covers how you can
use the features of the Microsoft<span style='font-size:7.0pt'>�</span>
DirectPlay<span style='font-size:7.0pt'>�</span> protocol in your application.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>You can use five DirectPlay
interfaces to send messages.</p>

<p class=Lb1><b><span
style='font-family:"Times New Roman",serif'>�� IDirectPlay8Peer</span></b></p>

<p class=Lb1><b><span
style='font-family:"Times New Roman",serif'>�� IDirectPlay8Client</span></b></p>

<p class=Lb1><b><span
style='font-family:"Times New Roman",serif'>�� IDirectPlay8Server</span></b></p>

<p class=Lb1><b><span
style='font-family:"Times New Roman",serif'>�� IDirectPlay8LobbyClient</span></b></p>

<p class=Lb1><b><span
style='font-family:"Times New Roman",serif'>�� IDirectPlay8LobbiedApplication</span></b></p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Depending on which interface
your application is using to send messages, you send a message by calling a
method named either <b>Send</b>, or <b>SendTo</b>. While the usage of these
five methods is similar, they vary in detail. Refer to the appropriate
reference pages for further discussion. </p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[Visual Basic]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>You can use five DirectPlay
objects to send messages.</p>

<p class=Lb1><b><span
style='font-family:"Times New Roman",serif'>�� DirectPlay8Peer</span></b></p>

<p class=Lb1><b><span
style='font-family:"Times New Roman",serif'>�� DirectPlay8Client</span></b></p>

<p class=Lb1><b><span
style='font-family:"Times New Roman",serif'>�� DirectPlay8Server</span></b></p>

<p class=Lb1><b><span
style='font-family:"Times New Roman",serif'>�� DirectPlay8LobbyClient</span></b></p>

<p class=Lb1><b><span
style='font-family:"Times New Roman",serif'>�� DirectPlay8LobbiedApplication</span></b></p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Depending on which object your
application is using to send messages, you send a message by calling a method
named either <b>Send</b>, or <b>SendTo</b>. While the usage of these five
methods is similar, they vary in detail. Refer to the appropriate reference
pages for further discussion. </p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>The <b>Send/Sendto </b>method's
parameters might allow you to control many of the DirectPlay protocol's
features. For example, the <i>dwFlags</i> field of <b>IDirectPlay8Peer::SendTo</b>
allows you to specify:</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� The message's priority level.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Whether the message is reliable
or unreliable.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Whether the message is
sequential or non-sequential.</span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Refer to the appropriate method
reference for further details.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>When your application receives a
message, your callback function will receive a DPN_RECEIVE message. The
associated structure contains a pointer to the data block, along with
information such as the source of the message. </p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[Visual Basic]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>The <b>Send/Sendto </b>method's
parameters might allow you to control many of the DirectPlay protocol's
features. For example, the <i>lFlags</i> field of <b>DirectPlay8Peer.SendTo</b>
allows you to specify:</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� The message's priority level.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Whether the message is reliable
or unreliable.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Whether the message is
sequential or non-sequential.</span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Refer to the appropriate method
reference for further details.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>When your application receives a
message, DirectPlay will call your message handler's <b>DirectPlay8Event.Receive</b>
method. The associated type contains a pointer to the data block, along with
information such as the source of the message. </p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<h2 style='page-break-after:avoid'>DirectPlay Callback Functions and
Multithreading Issues</h2>

<p class=MsoNormal style='margin-bottom:6.0pt'>Microsoft<span style='font-size:
7.0pt'>�</span> DirectPlay<span style='font-size:7.0pt'>�</span> and DirectPlay
Voice both require you to implement and register several callback functions to
handle the events fired by DirectPlay. DirectPlay is multithreaded and will
fire multiple events concurrently. It is possible that your application will
receive multiple overlapping callbacks.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>DirectPlay maintains a thread
pool to service callback indications, and your callback is invoked on a thread
from the pool of threads maintained by DirectPlay. The size of this thread pool
is configurable on a per process basis in Microsoft Windows 2000. Also,
DirectPlay will use I/O completion ports when running on Windows 2000. I/O
completion ports is an advanced topic beyond the scope of this document, and it
is recommended that you look in the Microsoft Developer Network documents or in
one of the Win32 multithreading references currently available.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>In order to correctly and
reliably access data in DirectPlay callbacks, you are required to implement a
method of multithreading synchronization. This is known as making your callback
<i>re-entrant</i> or <i>threadsafe</i>.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>The Microsoft Windows family of
operating systems currently offers three methods of synchronizing data in
multithreaded environments:</p>

<p class=Lb1><b><span
style='font-family:"Times New Roman",serif'>�� </span></b><span
style='font-family:"Times New Roman",serif'>Mutex Objects</span></p>

<p class=Lb1><b><span
style='font-family:"Times New Roman",serif'>�� </span></b><span
style='font-family:"Times New Roman",serif'>Semaphore Objects</span></p>

<p class=Lb1><b><span
style='font-family:"Times New Roman",serif'>�� </span></b><span
style='font-family:"Times New Roman",serif'>Critical Section Objects</span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'>The DirectPlay voice samples
that ship with the DirectX 8.0 SDK demonstrate synchronization using Critical
Section Objects. If you wish to implement a Mutex or Semaphore Object, these
topics are discussed in the Microsoft Platform SDK as well as in many reference
books. Implementing any of these synchronization methods requires an expert
knowledge level in these areas due of the level of complexity and difficulty in
debugging should any issues arise.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>The DirectPlay threading model
is optimized for maximum efficiency and there are no thread context switches
during &quot;send&quot; operations and during &quot;indication&quot; messages,
including receive messages.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>This section discusses
DirectPlay Networking Callbacks.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>See Implementing a Callback
Function in DirectPlay and DirectPlay Voice for more information.</p>

<h3 style='page-break-after:avoid'>DirectPlay Networking Callbacks</h3>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[Visual Basic]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>This topic pertains only to
applications written in C++.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>Microsoft<span style='font-size:
7.0pt'>�</span> DirectPlay<span style='font-size:7.0pt'>�</span> networking
callback functions are of type PFNDPNMESSAGEHANDLER. Depending on the type of
networking session, you register the address of your callback function with
IDirectPlay8Peer::Initialize, IDirectPlay8Client::Initialize, or
IDirectPlay8Server::Initialize.</p>

<h5 style='page-break-after:avoid'>Synchronization Issues</h5>

<p class=MsoNormal style='margin-bottom:6.0pt'>You must employ one of the three
thread synchronization objects in order to maintain the integrity of your game
data during processing in a DirectPlay callback.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>In order to understand how your
game data could be corrupted, consider that your callback inserts a packet of
game data into a structure. If another thread enters the callback reentrantly
before the first callback has completed, it is possible that this thread could
also attempt to access the structure at the same location in memory and change
the data. Therefore, the data placed in the structure by the first thread is
overwritten by the data placed in the structure by the second thread. Please
note that this is an oversimplified example of multithreading and there are
many other implications to not properly synchronizing multiple threads. Again,
it is advisable to achieve an expert level of knowledge in implementing
multithreaded callbacks before you attempt to create your own.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>See Implementing a DirectPlay
Networking Callback Using Critical Section Objects for an example of how to
synchronize data in a DirectPlay networking session.</p>

<h5 style='page-break-after:avoid'>Worker Threads</h5>

<p class=MsoNormal style='margin-bottom:6.0pt'>You have the option of creating
your own &quot;worker threads&quot;. A worker thread is another multithreaded
application defined callback that is created to process game data independently
of the DirectPlay callbacks. The most common way of accomplishing this is to
buffer data received during a DirectPlay networking callback thread. Then, a
new thread is created and a message is sent to your worker thread callback to
notify it to process the buffered data.</p>

<h5 style='page-break-after:avoid'>Multithreading Performance Issues and
Asynchronous Operations</h5>

<p class=MsoNormal style='margin-bottom:6.0pt'>It is important to carefully
consider how much time is spent processing messages in DirectPlay callbacks. If
you process a lot of data within the DirectPlay callbacks and you employ a data
locking mechanism to synchronize threads, you will run into blocking problems
as other threads wait to enter the callback.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>If you choose to implement a
worker thread and offset the processing of game data to another callback, you
run the risk of adding a lot of overhead processing time as the CPU switches
context between the threads you create and the threads created by DirectPlay.
This should be done only if the game data requires a large amount of processing
time, and the data is not critical to the real time operation of the game. For
example, it is not recommended to process player location data in a worker
thread because this data is critical to positioning players in real time within
the game.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>You can also return <b>DPNSUCCESS_PENDING</b>
from the callback, create a pointer to the data buffer, and make that pointer
available the worker thread. When the worker thread is finished processing the
game data, it calls the ReturnBuffer method of either IDirectPlay8Peer or
IDirectPlay8Client, depending on the topology used.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>&nbsp;</p>

<h2 style='page-break-after:avoid'>Understanding DirectPlay Voice</h2>

<p class=MsoNormal style='margin-bottom:6.0pt'>Microsoft<span style='font-size:
7.0pt'>�</span> DirectPlay<span style='font-size:7.0pt'>�</span> Voice is a
full-voice communications API that is integrated with DirectPlay for network
session management and network transport. </p>

<p class=MsoNormal style='margin-bottom:6.0pt'>DirectPlay Voice is also
integrated with DirectPlay Sound for voice recording and playback, and all
DirectPlay Sound audio features are inherited including the ability to target
voice data to different playback buffers and the use of special audio effects
such as three-dimensional sound positioning.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>DirectPlay Voice Networking</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>DirectPlay Voice Topologies</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Voice Host Migration</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Audio Device Testing</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Voice Codecs</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Automatic Gain Control</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Transmission Control</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Capture Focus</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Jitter Buffers</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Working Set Guidelines</p>

<h3 style='page-break-after:avoid'>DirectPlay Voice Networking</h3>

<p class=MsoNormal style='margin-bottom:6.0pt'>Microsoft<span style='font-size:
7.0pt'>�</span> DirectPlay<span style='font-size:7.0pt'>�</span> Voice uses a
DirectPlay session for media-independent network transport and player
management. The DirectPlay Voice API does not duplicate session control
features from DirectPlay. A DirectPlay network transport session must also be
created before DirectPlay Voice can transmit and receive voice communications.
DirectPlay Voice can use either the IDirectPlay4 object or IDirectPlay8 object
for network transport.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Note that if DirectPlay Voice is
being used in-process with a multiplayer game, the game will most likely also
use the transport session to exchange its game-specific data. This makes it
possible to optimize the use of network resources between the game and voice
data.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>It is also acceptable to create
and use a transport session specifically for the voice session, as would be the
case for a standalone voice conferencing application.</p>

<h3 style='page-break-after:avoid'>DirectPlay Voice Topologies</h3>

<p class=MsoNormal style='margin-bottom:6.0pt'>Microsoft<span style='font-size:
7.0pt'>�</span> DirectPlay<span style='font-size:7.0pt'>�</span> Voice sessions
require a DirectPlay network session to transport voice communication. Once the
network session has been created, a DirectPlay Voice object can be created to
use one of three topologies.</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Peer-to-Peer Voice Topology</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Forwarding Server Voice Topology</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Mixing Server Sessions</span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'>The choice of topology is
dependent on several factors, and these factors are discussed in the individual
DirectPlay Voice topology topics. Note that not all voice topologies can be
transported over all types of DirectPlay networking sessions.</p>

<h4 style='page-break-after:avoid'>Peer-to-Peer Voice Topology</h4>

<p class=MsoNormal style='margin-bottom:6.0pt'>In a Microsoft<span
style='font-size:7.0pt'>�</span> DirectPlay<span style='font-size:7.0pt'>�</span>
Voice session using a peer-to-peer topology, each voice-session client streams
its voice audio data directly to every other voice-session client. Each client
receives all individual incoming voice audio streams, mixes the received
streams, and plays the resulting mixed signal on the client's computer.</p>

<p class=Art><span style='font-family:"Times New Roman",serif'><img width=370
height=232 id="Picture 3" src="dplay_files/image004.gif"></span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'>The advantage of using a
peer-to-peer topology is that no computer in the voice session requires high
bandwidth or processor power. However, the bandwidth and processor usage on
each client's computer varies according to the number of incoming and outgoing
audio streams. The number of outgoing voice audio streams is equal to the
number of targets participating in the voice session, unless the network
provider is capable of true multicasting, as noted below. The number of
incoming voice audio streams depends on how many other voice-session clients
are targeting the client in question and also on how many of the other clients
are speaking.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>As a game design consideration,
it is not useful for a voice-session client to be the target of more than about
six to eight other clients. If all six to eight clients are speaking at once,
the conversation can become confusing, and communication between clients can be
difficult.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>If the DirectPlay network
session supports true multicasting, the number of outgoing voice audio streams
can be reduced considerably. If all clients are part of a multicast network and
the target of the voice stream is a DirectPlay group, there is only one
outgoing stream.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>A DirectPlay voice session using
a peer-to-peer voice topology supports 3-D spatialization of the voice data
using the <b>IDirectPlayVoiceClient::Create3DSoundBuffer</b> method.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[Visual Basic]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>A DirectPlay voice session using
a peer-to-peer voice topology supports 3-D spatialization of the voice data
using the <b>DirectPlay8VoiceClient.Create3DSoundBuffer</b> method.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>It is important to note that a
voice session using a peer-to-peer voice topology cannot be used if the network
transport is a client/server session.</p>

<h4 style='page-break-after:avoid'>Forwarding Server Voice Topology</h4>

<p class=MsoNormal style='margin-bottom:6.0pt'>In a Microsoft<span
style='font-size:7.0pt'>�</span> DirectPlay<span style='font-size:7.0pt'>�</span>
voice session using a forwarding server topology, one computer in the session
acts as a forwarding server. Each client in the voice session streams voice
data to the forwarding server, which then forwards the voice data to all other
clients in the session. Each client receives all incoming audio streams
forwarded from the forwarding server. Each client's computer then mixes the
incoming streams and plays them back.</p>

<p class=Art><span style='font-family:"Times New Roman",serif'><img width=442
height=255 id="Picture 2" src="dplay_files/image005.gif"></span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'>The outgoing bandwidth
requirement on each client in a voice session using a forwarding server
topology is constant because there is only one outgoing voice audio stream. The
incoming bandwidth and processor requirements are identical to the requirements
of a voice session using a peer-to-peer topology, but they vary depending on
the number of incoming voice audio streams. </p>

<p class=MsoNormal style='margin-bottom:6.0pt'>The server has much higher
bandwidth requirements than the individual clients in a forwarding server
DirectPlay voice session. However, the processor requirements are not high
because no compression or decompression of voice data occurs on the server. This
reduced load on the computer's processor also means that an individual client's
computer with a high bandwidth connection can host the forwarding server
without adversely affecting the performance of the individual client's computer
or the performance of a game server and/or client program running on the same
computer.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Note that in a voice session
using a peer-to-peer topology, the outgoing bandwidth requirements on the
individual clients are usually much higher than the incoming bandwidth
requirements. Therefore, reducing the outgoing bandwidth requirement to a
single stream of audio can result in a significant reduction in total bandwidth
usage. For example, if a client is taking part in an eight-person voice session
in which all clients can hear one another, the client has seven outgoing voice
streams each time voice data is captured and transmitted on his or her
computer. However, it is rare that all clients talk at once, so there are most
likely fewer than two or three incoming voice streams at any one time.</p>

<h4 style='page-break-after:avoid'>Mixing Server Sessions</h4>

<p class=MsoNormal style='margin-bottom:6.0pt'>In mixing server sessions, one
computer in the session acts as a mixing server. Each client streams its voice
data to the mixing server. The mixing server examines the targets of each voice
stream, performs decompression, mixing, and recompression as appropriate to
generate a mixed stream of audio data for each client. Each client receives
this single stream of pre-mixed audio data and plays it back.</p>

<p class=Art><span style='font-family:"Times New Roman",serif'><img width=442
height=255 id="Picture 1" src="dplay_files/image006.gif"></span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'>The outgoing bandwidth, incoming
bandwidth, and CPU requirement on the client in a mixing server session is
easily predictable because each client has only one outgoing stream of audio to
compress and send, and one incoming stream of audio to decompress and play
back.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>The mixing server has much
higher bandwidth and CPU requirements than do the clients. Typically, the
mixing server is either a completely dedicated computer, or it shares a
computer with a dedicated game server.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>Mixing server voice sessions do
not support 3-D spatialization of the voice data through the <b>IDirectPlayVoiceClient::Create3DSoundBuffer</b>
method.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[Visual Basic]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>Mixing server voice sessions do
not support 3-D spatialization of the voice data through the
DirectPlayVoiceClient8.Create3DSoundBuffer method.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>You can run mixing server voice
sessions using either a peer-to-peer or a client/server transport session.</p>

<h3 style='page-break-after:avoid'>Voice Host Migration</h3>

<p class=MsoNormal style='margin-bottom:6.0pt'>In a peer-to-peer Microsoft<span
style='font-size:7.0pt'>�</span> DirectPlay<span style='font-size:7.0pt'>�</span>
network session, one client of the networking session acts as host. If that
host should exit the session or stop responding for any reason, another client
in the session is elected as host.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>In a DirectPlay voice session, a
similar process of host migration occurs in peer-to-peer voice sessions, except
that the voice host migrates independently of the DirectPlay network session.
The voice host migrates when the server calls <b>IDirectPlayVoiceServer::StopSession</b>
or if the voice host stops responding. When the voice host migrates, each
client in the voice session receives a DVMSG_HOSTMIGRATED callback. The
structure passed to the new host has a valid <b>pdvServerInterface</b> pointer
and can begin making <b>IDirectPlayVoiceServer</b> calls.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[Visual Basic]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>In a DirectPlay voice session, a
similar process of host migration occurs in peer-to-peer voice sessions, except
that the voice host migrates independently of the DirectPlay network session.
The voice host migrates when the server calls <b>DirectPlayVoiceServer8.StopSession</b>
or if the voice host stops responding. When the voice host migrates, the <b>DirectPlayVoiceEvent8.HostMigrated</b>
method is called on each of the clients. If the local client has become the new
voice session host, the <i>NewServer</i> parameter will point to the newly
created <b>DirectPlayVoiceServer8</b> object that can be used by the local
client for providing host services. If the local client is not the new host,
the NewServer parameter will be NULL.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<h3 style='page-break-after:avoid'>Audio Device Testing</h3>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>Microphone setup is supported by
the <b>IDirectPlayVoiceTest</b> interface. This interface has one method, <b>IDirectPlayVoiceTest::CheckAudioSetup</b>,
that can be used to run the test wizard. This wizard confirms that your system
properly supports full duplex operation and ensures your microphone and
playback settings are correct. You need to run the wizard only once for each
combination of playback and capture device you select. Each time your
application starts, you should test the configuration by calling <b>IDirectPlayVoiceTest::CheckAudioSetup</b>
with the <i>dwFlags</i> parameter set to DVFLAGS_QUERYONLY. This enables you to
quickly test whether the device configuration has changed since you last tested
them. If your devices have not been tested, you should run <b>IDirectPlayVoiceTest::CheckAudioSetup</b>
again to invoke the wizard. If you do not do so, then <b>IDirectPlayVoiceClient::Connect</b>
will return DVERR_RUNSETUP, and you will not be able to initialize DirectPlay
Voice. </p>

<p class=MsoNormal style='margin-bottom:6.0pt'>If the user's sound card does
not have full duplex capability, it can only listen to voice communications. It
cannot send voice communications because the game typically holds the audio
card in playback mode. To prevent problems, DirectX 8.0 does not enable
switching dynamically between playback and capturing. The DirectX audio setup
wizard provides feedback to the user on the duplexing capabilities of the
system.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[Visual Basic]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>Microphone setup is supported by
the <b>DirectPlayVoiceTest8.CheckAudioSetup</b> method. </p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Calling this method invokes the
DirectX audio setup wizard, which runs tests and confirms that the system
properly supports full duplex operation and ensures microphone and playback
settings are correct. You need to run the wizard only once for each combination
of playback and capture device you select. Each time your application starts,
you should test the configuration by calling <b>DirectPlayVoiceTest8.CheckAudioSetup</b>
with the <i>lFlags</i> parameter set to DVFLAGS_QUERYONLY. This enables you to
quickly test whether the device configuration has changed since your devices
were last tested. If your devices have not been tested, you should run <b>DirectPlayVoiceTest8.CheckAudioSetup</b>
again to invoke the wizard. If the configuration has changed since the last
test and you have not run the wizard again, <b>DirectPlayVoiceClient8.Connect</b>
will return DVERR_RUNSETUP, and you will not be able to initialize DirectPlay
Voice. </p>

<p class=MsoNormal style='margin-bottom:6.0pt'>If the user's sound card does
not have full duplex capability, it can only listen to voice communications. It
cannot send voice communications because the game typically holds the audio
card in playback mode. To prevent problems, DirectX 8.0 does not enable
switching dynamically between playback and capturing. The DirectX audio setup
wizard provides feedback to the user on the duplexing capabilities of the
system.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>Note that there are still many
computer systems in active use that do not include a full duplex sound card.
Full duplex sound cards came into popular use in 1998, although at the time few
of the audio card drivers had full duplex operation enabled. Customers who
purchased new systems in 1999 or upgraded drivers in 1999 are more likely to
have full duplex capability. </p>

<h3 style='page-break-after:avoid'>Voice Codecs</h3>

<p class=MsoNormal style='margin-bottom:6.0pt'>The compression/decompression
(codec) algorithms provided specifically with Microsoft<span style='font-size:
7.0pt'>�</span> DirectPlay<span style='font-size:7.0pt'>�</span> are
voice-quality codecs. They are all 8 kHz, 16-bit mono-format�based algorithms.
Third-party codecs are not supported, and you cannot write proprietary codecs
for use with DirectPlay Voice.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>It is important to note that as
the bandwidth requirements drop, the audio quality of the voice data also
drops. The following table describes the sound quality of each codec.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Codecs cannot be dynamically
switched during a game voice session, and all users must use the same codec in
a voice session. However, a game could possibly create an appropriate user
interface to force codec switching by dropping a current session and creating a
new session using a different codec. This would be appropriate if the game
application's users were jumping from a lobby chat to a game.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>As with all other game setup
parameters, the host should control the codec used. The voice-session host does
not necessarily have to be the same as the game-data host. </p>

<p class=MsoNormal style='margin-bottom:6.0pt'>As with any form of network
communication, it is important to analyze the cost of the voice communication
to ensure that adequate bandwidth is available to support communication of the
game data and voice data.� Analyzing the voice bandwidth consumption is
straightforward. Estimate the number of simultaneous voice streams that you
anticipate and multiply that number by the sum of the bandwidth required by the
codec and the protocol overhead.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>CPU consumption is another
factor to consider when choosing a codec. Even low bandwidth codecs typically
require about 8 percent of a 200 megahertz (MHz) Pentium processor's resources
to encode a voice stream and an additional 4 percent to decode. As with network
bandwidth, CPU resource consumption is additive per stream.</p>

<h3 style='page-break-after:avoid'>Automatic Gain Control</h3>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>Microsoft� DirectPlay� Voice
offers functionality to adjust the hardware input volume on the sound card
automatically to provide the best recording input level possible. To enable
Automatic Gain Control, set the DVCLIENTCONFIG_AUTORECORDVOLUME flag in the <i>dwFlags</i>
member of the <b>DVCLIENTCONFIG</b> structure when you set the client
configuration. Automatic Gain Control can be activated or deactivated at any
time during the voice session.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[Visual Basic]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>Microsoft� DirectPlay� Voice
offers functionality to adjust the hardware input volume on the sound card
automatically to provide the best recording input level possible. To enable
Automatic Gain Control, set the DVCLIENTCONFIG_AUTORECORDVOLUME flag in the <i>lFlags</i>
member of the DVCLIENTCONFIG structure when you set the client configuration.
Automatic Gain Control can be activated or deactivated at any time during the
voice session.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>Most game applications should
use automatic gain control because it requires a negligible amount of game
resources and prevents the need for an in-game volume recording control. Users
are not required to set the level themselves, yet they experience the highest
quality of voice transmission and reception possible.</p>

<h3 style='page-break-after:avoid'>Transmission Control</h3>

<p class=MsoNormal style='margin-bottom:6.0pt'>To keep the performance
requirements of Microsoft<span style='font-size:7.0pt'>�</span> DirectPlay<span
style='font-size:7.0pt'>�</span> Voice low, voice data should be transmitted
only when the user is speaking. There are two methods to control voice data
transmission. The choice of which method to use depends on your game's design
considerations.</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Voice Activation</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Push to Talk</span></p>

<p class=Leh>&nbsp;</p>

<h4 style='page-break-after:avoid'>Voice Activation</h4>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>With voice activated
transmission control, the microphone input is constantly analyzed to determine
if the user is speaking. Voice activation has two benefits. It does not require
the user to do anything more than speak into the microphone. Also, it is easily
coded because it requires only setting the <i>dwFlags</i> parameter of the
DVCLIENTCONFIG structure to DVCLIENTCONFIG_AUTOVOICEACTIVATED when the voice
session is connected.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[Visual Basic]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>With voice-activated
transmission control, the microphone input is constantly analyzed to determine
if the user is speaking. Voice activation has two benefits. It does not require
the user to do anything more than speak into the microphone. Also, it is easily
coded because it requires only setting the <i>lFlags</i> parameter of the
DVCLIENTCONFIG structure to DVCLIENTCONFIG_AUTOVOICEACTIVATED when the voice
session is connected.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>However, one drawback of voice
activation is that sounds such as the user breathing directly on the
microphone, high levels of ambient sound caused by a noisy environment, or set
of external speakers playing back the game's audio could cause unwanted voice
activation. In addition, low-quality microphones exaggerate this possibility. </p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<h4 style='page-break-after:avoid'>Push to Talk</h4>

<p class=MsoNormal style='margin-bottom:6.0pt'>Push-to-talk transmission
control requires users to actively select when they want to transmit voice
data. With this transmission control method, there is no danger that anything
besides voice data will be transmitted. This method is analogous to pushing the
Talk button on a two-way radio, and this functionality adds reality to certain
game genres such as first-person shooters. Another benefit of using this method
is that requiring users to actively select when they want to speak reduces the
number of users speaking at once. This transmission control requires more
design and development than voice activation because user-control functionality
is required.</p>

<h3 style='page-break-after:avoid'>Capture Focus</h3>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>The concept of capturing focus
is integral to creating lobbyable game applications and lobby applications with
Microsoft<span style='font-size:7.0pt'>�</span> DirectPlay<span
style='font-size:7.0pt'>�</span> Voice support. If your game application does
not properly implement focus capture, it is possible that voice communication
will not function if your game was launched from a lobby application. </p>

<p class=MsoNormal style='margin-bottom:6.0pt'>To illustrate this point,
consider two players who meet in a lobby application that has DirectPlay Voice
support. The two players agree to launch the game. After the game is launched,
the lobby application loses focus on each player's computer, and each copy of
the game application gains focus. If the game application does not properly
gain focus from the lobby application, it is possible that the lobby
application can still have focus while the game application is running.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>For example, this will occur if
the first player's lobby application retains focus while the game session is
running while the second player's game session gains focus from the lobby
application. From the second player's perspective, the first player's voice
session has fallen back to half-duplex. The second player can hear the first
player, but the first player cannot hear the second player. From the first
player's perspective, the voice session has ended because the second player
does not seem to be speaking. Also, the first player does not know that the
second player can hear him or her.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Note that this behavior is by
design. Consider the same scenario as above, but when the first player attempts
to start the game session from the lobby application, there is a problem and
the session fails to start. If the second player's session starts successfully,
that player can hear the voice of the first player and the first player can
inform the second player that their game session failed. Both players might
then drop back to the lobby and attempt to start the session once again.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>To handle capture focus
properly, your game application must set the <i>hwndAppWindow</i> parameter in
the DVSOUNDDEVICECONFIG structure to the window handle that will have focus
when the game is running. The DirectPlay Voice session can then be created
through a call to Connect. The game application must then handle the
DVMSGID_LOSTFOCUS and DVMSGID_GAINFOCUS messages.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>See <b>Implementing Capture
Focus</b> for more information.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[Visual Basic]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>This topic pertains only to applications
written in C++.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<h3 style='page-break-after:avoid'>Jitter Buffers</h3>

<p class=MsoNormal style='margin-bottom:6.0pt'>Microsoft<span style='font-size:
7.0pt'>�</span> DirectPlay<span style='font-size:7.0pt'>�</span> Voice features
a jitter buffer, an adaptive buffering algorithm that provides optimal voice
quality with the least amount of latency. </p>

<p class=MsoNormal style='margin-bottom:6.0pt'>On busy networks, individual
packets of voice data information might arrive in a different sequence from
that in which they were encoded on the host computer. Because voice data is
sequential in nature, these incoming packets must be queued for a period of
time so that delayed packets have an opportunity to arrive and be played back
in order.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>If the jitter buffer is set to
maximize the quality voice communication, it takes longer for the required
number of voice packets to arrive and be queued for play. The result is voice
latency, and the effect is that voice communication is not heard in real time.
Instead, the voice data might be heard anywhere from a fraction of a second to
several seconds after it was recorded. This can introduce problems during
cooperative gameplay because events can occur in the game but players will not
be able to communicate information based on those events in real time. For
example, if a player in a first-person shooter is about to be attacked from
behind and a teammate attempts to warn the player, the voice communication
might not be heard until after the player has been attacked.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>If the jitter buffer is set to a
reduce latency, the number of packets required to fill the queue is reduced.
However, it is possible that not all sequential packets will arrive in time
and, as a result, voice data will be missing from the buffer when it is played.
The voice communication will be heard much closer to the actual time it was
recorded. However, it will have a &quot;broken-up&quot; quality.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>The DirectPlay jitter buffer
uses two methods to determine how to provide the best quality of voice
communication with the least amount of latency. First, network conditions are
monitored to determine the amount of lag or network congestion. The size of the
jitter buffer, or queue, is then dynamically sized to keep latency as low as
possible while providing the least amount of voice break up. </p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>The default behavior of
DirectPlay Voice jitter buffer is to automatically adjust to network
conditions. You can manually adjust how closely the algorithm tracks network
conditions using the <i>dwBufferAggressiveness</i> and <i>dwBufferQuality</i>
members of the <b>DVCLIENTCONFIG</b> structure. The higher the level of
&quot;aggressiveness&quot;, the more closely the algorithm monitors network
conditions. In general, the higher the quality value, the higher the quality of
the voice but the higher the latency. The lower the quality value, the lower
the latency but the lower the quality of the voice. </p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[Visual Basic]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>The default behavior of
DirectPlay Voice jitter buffer is to automatically adjust to network
conditions. You can manually adjust how closely the algorithm tracks network
conditions using the <i>lBufferAggressiveness</i> and <i>lBufferQuality</i>
members of the DVCLIENTCONFIG structure. The higher the level of
aggressiveness, the more closely the algorithm monitors network conditions. In
general, the higher the quality value, the higher the quality of the voice but
the higher the latency. The lower the quality value, the lower the latency but
the lower the quality of the voice. </p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>It is important to choose an
appropriate level of aggressiveness for network conditions when your game
application is running because selecting a high level of aggressiveness during
times of steady network performance can cause the algorithm to misinterpret a
transitory problem and overcompensate for a problem that might not exist. </p>

<h3 style='page-break-after:avoid'>Working Set Guidelines</h3>

<p class=MsoNormal style='margin-bottom:6.0pt'>Determining the best
configuration of transport topology, voice topology, transmission control, and
codec depends on the type or genre of game you are creating, the number of
players that will participate in a single game session, and the type of connection
that will be targeted.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>It's important to note that the
number of players participating in the voice session is not necessarily the
number of players actually participating in the game session. For example, if
your game is a first-person shooter, voice communication can be represented in
the game as a radio or communicator that is offered as a time-limited powerup.
Also, the radio metaphor can be used to limit communication to radios in either
vehicles or stationary command stations.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>A second example to consider is
an online bridge game, which involves four players at one time. Because this is
a small working set, it is appropriate to choose a peer-to-peer voice topology
transported over a peer-to-peer network topology. This small working set also
allows for the use of voice activation as the mode of transmission control. The
peer-to-peer voice topology is easily implemented and does not require any
player to act as a server. If all four players use the Voxware SC6 codec, the
maximum resulting bandwidth is 4.2 Kbps per speech stream, including the codec
protocol overhead. Further assuming that game data requires negligible
bandwidth, the outgoing maximum bandwidth requirement for an individual speaker
is three independent streams to the other three players, or 12.6 Kbps. The
incoming stream to any client ranges from 0 if no other players are talking, to
12.6 Kbps if all three other players speak simultaneously. The CPU requirement
is 8 percent for encoding and 0 to 12 percent for decoding. This results in a
worst-case requirement of 25.2 Kbps. Therefore each player must have a minimum
of a 14,400-baud modem. </p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Another example is a squad
combat game that can involve up to 32 players split between 2 teams. Assume
that the game data requires a 28,800 baud modem. In this example, there is a
larger number of players and it is appropriate to choose a forwarding server
voice topology. Again, if all players use the Voxware SC6 codec, the bandwidth
requirements are the same as the bridge game above: 4.2 Kbps. In this example
we see that there is 4.2 Kbps outgoing when speaking, and a maximum of 12.6
Kbps incoming from the squad. The maximum CPU requirement is 8 percent of a
Pentium 200 for encode and 12 percent receiving. Therefore, each player
requires 28.8 Kbps for game data, and the greater incoming bandwidth of 12.6
Kbps requires a minimum 41,400 baud rate from each player's modem.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>The worst-case scenario for the
forwarding server itself is if all 32 players talk at once, requiring 134.4
Kbps. The server CPU use is minimal because the server is not encoding or
decoding the streams. It is merely redirecting them. More typically, there
might be 16 players talking simultaneously for 67.2 Kbps. </p>

<p class=MsoNormal style='margin-bottom:6.0pt'>To illustrate the difference
between choosing a mixing server voice topology and a forwarding server voice
topology, consider the same 32-player squad combat game discussed above. If a
mixing server voice topology is used, each client requires 4.2 Kbps to send and
4.2 Kbps to receive. The worst-case bandwidth requirements drop to 8.4 Kbps and
12 percent of the Pentium processor running at 200 MHz. This reduces the modem
requirement to a 33,600 Kbps baud rate for the client. </p>

<p class=MsoNormal style='margin-bottom:6.0pt'>For the server, the CPU burden
changes. The server is now decoding and re-encoding all incoming streams and is
also mixing the streams as required. The CPU burden mix the stream is
relatively low and is considered negligible. The worst case is the decoding and
encoding of 32 simultaneous streams. This results in a requirement of at least
a Pentium II processor running at 400 MHz for the voice service alone.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>&nbsp;</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>&nbsp;</p>

<h1 style='page-break-after:avoid'>Using DirectPlay</h1>

<p class=MsoNormal style='margin-bottom:6.0pt'>This section of the Microsoft<span
style='font-size:7.0pt'>�</span> DirectPlay<span style='font-size:7.0pt'>�</span>
documentation is designed to show you how to use the DirectPlay API to
implement a number of important aspects of multiplayer applications.</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Using DirectPlay Enumerations</span></p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>�������������������� Using
Player Context Values</p>

</div>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Implementing a Lobby Client</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Implementing a Lobbyable
Application</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Monitoring DirectPlay Network
Traffic with Netmon</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Implementing a Callback Function
in DirectPlay and DirectPlay Voice</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Implementing a DirectPlay
Networking Callback Using Critical Section Objects</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Using the DirectPlay DPNSVR
Application</span></p>

<h2 style='page-break-after:avoid'>Using DirectPlay Enumerations</h2>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>Enumeration is one of the ways
that Microsoft<span style='font-size:7.0pt'>�</span> DirectPlay<span
style='font-size:7.0pt'>�</span> provides information to applications.
Enumerations are used to collect data associated with a number of similar
elements. For instance, you can use an enumeration to obtain information about
each player in a session. To perform an enumeration, an application queries
DirectPlay for a particular type of information, and DirectPlay returns a data
structure for each related element, typically as an array of structures.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Most applications will need to
perform at least one and often several enumeration operations. Each DirectPlay
interface supports a different set of enumerations. Thus the details will vary
from application to application. The following is a list of available
enumerations, along with the interfaces that support each type of enumeration.</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Session hosts (<b>IDirectPlay8Peer</b>,
<b>IDirectPlay8Client</b>)</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Service providers (<b>IDirectPlay8Peer</b>,
<b>IDirectPlay8Client, IDirectPlay8Server</b>)</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Players (<b>IDirectPlay8Peer</b>,
<b>IDirectPlay8Server</b>)</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Groups (<b>IDirectPlay8Peer</b>,
<b>IDirectPlay8Server</b>)</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Group members (<b>IDirectPlay8Peer</b>,
<b>IDirectPlay8Server</b>)</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Local programs (<b>IDirectPlay8LobbyClient</b>)</span></p>

<p class=Le>&nbsp;</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>For more information, see
Implementing a DirectPlay Enumeration.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[Visual Basic]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>Enumeration is one of the ways
that Microsoft<span style='font-size:7.0pt'>�</span> DirectPlay<span
style='font-size:7.0pt'>�</span> provides information to applications.
Enumerations are used to collect data associated with a number of similar
elements. For instance, you can use an enumeration to obtain information about
each player in a session. To perform an enumeration, an application queries
DirectPlay for a particular type of information, and DirectPlay returns a data
type for each related element, typically as an array of types.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Most applications will need to
perform at least one and often several enumeration operations. Each DirectPlay
object supports a different set of enumerations. Thus the details will vary
from application to application. The following is a list of available
enumerations, along with the objects that support each type of enumeration.</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Session hosts (<b>DirectPlay8Peer</b>,
<b>DirectPlay8Client</b>)</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Service providers (<b>DirectPlay8Peer</b>,
<b>DirectPlay8Client, DirectPlay8Server</b>)</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Players (<b>DirectPlay8Peer</b>,
<b>DirectPlay8Server</b>)</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Groups (<b>DirectPlay8Peer</b>, <b>DirectPlay8Server</b>)</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Group members (<b>DirectPlay8Peer</b>,
<b>DirectPlay8Server</b>)</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Local programs (<b>DirectPlay8LobbyClient</b>)</span></p>

<p class=Le>&nbsp;</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>For more information, see
Implementing a DirectPlay Enumeration.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<h3 style='page-break-after:avoid'>Implementing a DirectPlay Enumeration</h3>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>Most Microsoft<span
style='font-size:7.0pt'>�</span> DirectPlay<span style='font-size:7.0pt'>�</span>
enumerations follow a standard pattern: call the appropriate enumeration
method, and examine the returned data array. The exception to this pattern is
host enumerations, which are discussed separately.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Before you can call the method
to obtain the data, you must allocate enough memory to contain the returned
data block. However, you typically do not know, in advance, how large that
array will be. Allocating a large enough block of memory to hold any conceivable
array will work, but is inefficient. Instead DirectPlay is allows you query for
the required array size, and then repeat the query to obtain the structure
itself. </p>

<p class=MsoNormal style='margin-bottom:6.0pt'>The following procedure outlines
how to enumerate the members of a group in a peer-to-peer game. The same
general procedure is followed by all other types of enumeration, except for
host enumerations. Because enumerations are often used to obtain a snapshot of
information that might be changing, you should perform enumerations in a loop
until you are successful.</p>

<p class=Ln1>�� 1.� Call <b>IDirectPlay8Peer::EnumGroupMembers</b>. This method
returns an integer array in the <i>prgdpnid</i> parameter that contains the ID
of each player in the group. The <i>pcdpnid</i> parameter is used to indicate
the number of elements in the array. Set the <i>pcdpnid</i> parameter to 0 to
request the appropriate value. Set <i>prgdpnid</i> to NULL.</p>

<p class=Ln1>�� 2.� When the method returns, <i>pcdpnid</i> will point to the
number of elements that will be in the array.</p>

<p class=Ln1>�� 3.� Allocate your array using the returned <i>pcdpnid</i>
value, and assign the array to the <i>prgdpnid</i> parameter.</p>

<p class=Ln1>�� 4.� Set <i>pcdpnid</i> to the value that was returned in the
first method call.</p>

<p class=Ln1>�� 5.� Call IDirectPlay8Peer::EnumGroupMembers again.</p>

<p class=Ln1>�� 6.� When the method returns the second time, check the return
value. If successful, the method will return S_OK, and the array will contain
the player's IDs.</p>

<p class=Ln1>�� 7.� If the method returns DPNERR_BUFFERTOOSMALL again, the
number of players has increased since the previous method call. Return to step
three and use the new <i>pcdpnid</i> value to increase the array size. Be
careful not to leak memory.</p>

<p class=Le>&nbsp;</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>In some cases, the method
returns an array of structures. In that case, you follow the same procedure,
but the value returned from the first method call gives you the size of the
array in bytes, instead of the number of elements in the array. Refer to the
individual method references for details.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>For more information, see
Enumerating Hosts.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[Visual Basic]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>Most DirectPlay enumerations
follow a standard pattern: determine how many items are to be enumerated and
call the appropriate enumeration method. The exception to this pattern is host
enumerations, which are discussed separately.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>The following procedure outlines
how to enumerate the members of a group in a peer-to-peer game. The same
general procedure is followed by all other types of enumeration, except for
host enumerations.</p>

<p class=Ln1>�� 1.� Call<b> DirectPlay8Peer.GetCountGroupMembers</b>. This
method returns the number of members in the group.</p>

<p class=Ln1 style='margin-left:24.0pt'><span style='font-family:"Arial",sans-serif'>2.
<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp; </span></span>Call <b>DirectPlay8Peer.GetGroupMember</b>
once for each member in the group. The method returns the ID of the specified
player.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>For more information, see
Enumerating Hosts.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<h4 style='page-break-after:avoid'>Enumerating Hosts</h4>

<p class=MsoNormal style='margin-bottom:6.0pt'>One way to arrange a session is
to have session hosts advertise themselves as available. This type of session
is referred to as a <i>broadcast session.</i> Peers or clients can look for a
game to join by enumerating the available hosts, selecting one, and then join
the game by sending a connection request. See <span style='position:relative;
top:-.5pt'>Peer-to-Peer Sessions</span>�or Client/Server Sessions for a
detailed discussion.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Unlike other enumerations, the
information needed to respond to a request for available hosts is not stored on
the local computer. Instead, a client or peer must broadcast a request, for
instance on their local subnet, and wait for available hosts to respond. Hosts,
on the other hand, must wait for these requests, and then respond
appropriately. There are thus two slightly different procedures, depending on
whether you are a potential session member, or a session host.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>The following procedure
illustrates how enumerate the available hosts for a peer-to-peer session. The
procedure for a client/server session is essentially the same. <b>IDirectPlay8Peer::EnumHosts</b>
is the method that starts the enumeration. The key parameters to set are <i>pApplicationDesc</i>,
<i>pdpaddrDeviceinfo, </i>and <i>pdpaddrHost.</i></p>

<p class=Ln1>�� 1.� Assign the GUID of the game you are interested in playing
to the <b>guidApplication</b> member of the <b>DPN_APPLICATION_DESC</b>
structure and assign the structure pointer to the <i>pApplicationDesc</i>
parameter.</p>

<p class=Ln1>�� 2.� Create an address object for your device and assign its
pointer to <i>pdpaddrDeviceinfo.</i> This object contains the information
needed to make a network connection.</p>

<p class=Ln1>�� 3.� To query a specific computer for available hosts, create a
host address object for that computer and assign its pointer to <i>pdpaddrHost</i>.
If you set this parameter to NULL, Microsoft<span style='font-size:7.0pt'>�</span>
DirectPlay<span style='font-size:7.0pt'>�</span> will create an address object
from the information contained in <i>pdpaddrDeviceinfo. </i>See DirectPlay
Addressing for further discussion of address objects. If you are using an IP or
IPX service provider, the query will then normally be broadcast to your local
subnet. If you set the DPNENUMHOSTS_OKTOQUERYFORADDRESSING flag, the service
provider may display a dialog box to the user to request address information.</p>

<p class=Ln1>�� 4.� Call <b>IDirectPlay8Peer::EnumHosts</b>.</p>

<p class=Ln1>�� 5.� Your callback message handler will then receive a series of
<b>DPN_MSGID_ENUM_HOSTS_RESPONSE </b>messages, one for each host that responds.</p>

<p class=Ln1 style='margin-left:23.4pt'><span style='font-family:"Arial",sans-serif'>6.
<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp; </span></span>Examine
the information returned to your message handler, select a session, and ask to
join it by calling <b>IDirectPlay8Peer::Connect</b>.</p>

<p class=Le>&nbsp;</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>If you want to be the host of a
broadcast session, advertise yourself as available, and wait for queries or
connection requests. The following procedure applies to peer-to-peer hosts, but
is essentially similar to the procedure for client/server hosts.</p>

<p class=Ln1>�� 1.� Call <b>IDirectPlay8Peer::SetPeerInfo</b> to specify the
static settings for your player.</p>

<p class=Ln1>�� 2.� Specify the configuration of the game by assigning values
the <b>DPN_APPLICATION_DESC</b> structure.</p>

<p class=Ln1>�� 3.� Call <b>IDirectPlay8Peer::Host</b> to advertise yourself as
a potential host. Set the <i>pdnAppDesc</i> parameter to the <b>DPN_APPLICATION_DESC</b>
structure defined in the previous step.</p>

<p class=Ln1>�� 4.� Wait for enumeration requests. They will take the form of a
<b>DPN_MSGID_ENUM_HOSTS_QUERY</b> message sent to your callback message
handler. If you wish to respond to the enumeration request, fill in the
DPN_APPLICATION_DESC and return S_OK. The peer will receive a <b>DPN_MSGID_ENUM_HOSTS_RESPONSE
</b>message with the information.</p>

<p class=Ln1>�� 5.� If the peer decides that they would like to join your
session, you will receive a <b>DPN_MSGID_INDICATE_CONNECT</b> message.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>See the Peer-to-Peer Sessions
and Client/Server Sessions sections for further discussion of how to arrange
and launch a game.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[Visual Basic]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>The following procedure
illustrates how enumerate the available hosts for a peer-to-peer session. The
procedure for a client/server session is essentially the same. <b>DirectPlay8Peer.EnumHosts</b>
is the method that starts the enumeration. The key parameters to set are <i>ApplicationDesc</i>,
<i>Deviceinfo, </i>and Addr<i>Host.</i></p>

<p class=Ln1>�� 1.� Assign the GUID of the game you are interested in playing
to the <b>guidApplication</b> member of the <b>DPN_APPLICATION_DESC</b> type
and assign assign it to the <i>ApplicationDesc</i> parameter.</p>

<p class=Ln1>�� 2.� Create a <b>DirectPlay8Address</b> object for your device
and assign it to <i>Deviceinfo.</i> This object contains the information needed
to make a network connection.</p>

<p class=Ln1>�� 3.� To query a specific computer for available hosts, create a <b>DirectPlay8Address
</b>object for the host computer and assign it to <i>pdpaddrHost</i>. If you
set leave the object empty, DirectPlay will create an address from the
information contained in <i>pdpaddrDeviceinfo. </i>See DirectPlay Addressing
for further discussion of address objects. If you are using an IP or IPX
service provider, the query will then normally be broadcast to your local
subnet.</p>

<p class=Ln1>�� 4.� Call <b>DirectPlay8Peer.EnumHosts</b>.</p>

<p class=Ln1>�� 5.� DirectPlay will then make a series of calls to your message
handler's <b>DirectPlay8Event.EnumHostsResponse</b> method, once for each host
that responds.</p>

<p class=Ln1 style='margin-left:23.4pt'><span style='font-family:"Arial",sans-serif'>6.
<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp; </span></span>Examine
the information returned to your message handler, select a session, and ask to
join it by calling <b>DirectPlay8Peer.Connect</b>.</p>

<p class=Le>&nbsp;</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>If you want to be the host of a
broadcast session, advertise yourself as available, and wait for queries or
connection requests. The following procedure applies to peer-to-peer hosts, but
is essentially similar to the procedure for client/server hosts.</p>

<p class=Ln1>�� 1.� Call <b>DirectPlay8Peer.SetPeerInfo</b> to specify the
static settings for your player.</p>

<p class=Ln1>�� 2.� Specify the configuration of the game by assigning values
the <b>DPN_APPLICATION_DESC</b> type.</p>

<p class=Ln1>�� 3.� Call <b>DirectPlay8Peer.Host</b> to advertise yourself as a
potential host. Set the <i>AppDesc</i> parameter to the <b>DPN_APPLICATION_DESC</b>
type defined in the previous step.</p>

<p class=Ln1>�� 4.� Wait for enumeration requests. They will take the form of a
call to your message handlers <b>DirectPlay8Peer.EnumHostsQuery</b> method. If
you wish to respond to the enumeration request, fill in the <b>DPN_APPLICATION_DESC</b>
type and set <i>fRejectMsg</i> to False. </p>

<p class=Ln1>�� 5.� If the peer decides that they would like to join your
session, DirectPlay will call your message handler's <b>DirectPlay8Event.IndicateConnect</b>
method.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>See the Peer-to-Peer Sessions
and Client/Server Sessions sections for further discussion of how to arrange
and launch a game.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<h2 style='page-break-after:avoid'>Using Player Context Values</h2>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>Most applications will want to
associate some data with each player. However, when you receive a message that
is associated to a player, you need some way to access that data quickly.
Player context values are designed to provide you with an efficient way to
access your player data. </p>

<p class=Ns><span style='font-family:"Times New Roman",serif'>&nbsp;</span></p>

<p class=Nh>Note</p>

<p class=Np1>Only the <b>IDirectPlay8Peer</b> and <b>IDirectPlay8Server</b>
interfaces use player context values. They are not needed for the <b>IDirectPlay8Client</b>
interface because clients use this interface to communicate only with the
server, not other clients.</p>

<p class=Ne>&nbsp;</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Defining a Player Context Value</span></p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>�������������������� Managing
Player Context Data</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[Visual Basic]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>This topic pertains only to
applications written in C++.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<h3 style='page-break-after:avoid'>Defining a Player Context Value</h3>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>To user player context values,
you need to have a block of data on your system for each player, typically in
the form of a structure. A player context value is normally an index into an
array of pointers to the various players' data blocks. When you receive a
message from a player, there is no need for time-consuming operations such as
searching for the player's ID in a table. The index contained in the player
context value allows you to quickly obtain the necessary pointer. </p>

<p class=MsoNormal style='margin-bottom:6.0pt'>You define a player context
value when you handle the <b>DPN_MSGID_CREATE_PLAYER</b> message that notifies
you that a player has been added to the game. Host's can also define a player
context value when they handle the <b>DPN_MSGID_INDICATE_CONNECT</b> message.
That player context value will be set in the subsequent <b>DPN_MSGID_CREATE_PLAYER</b>
message. When the host processes that message, it has the option of changing
the player context value. To create a player context value:</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Allocate a structure to hold the
player's data.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Add the structure pointer to
your player data array.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Assign the index of that pointer
to the <b>pvPlayerContext</b> member of the message's <b>DPNMSG_CREATE_PLAYER</b>
structure.</span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Microsoft<span style='font-size:
7.0pt'>�</span> DirectPlay<span style='font-size:7.0pt'>�</span> does not
specify how you should obtain the data to populate the structure. Each game is
responsible for handling that issue in its own way.</p>

<p class=Ns><span style='font-family:"Times New Roman",serif'>&nbsp;</span></p>

<p class=Nh>Note</p>

<p class=Np1>The only place you can define a player context value is in a <b>DPN_MSGID_CREATE_PLAYER</b>
or <b>DPN_MSGID_INDICATE_CONNECT </b>message handler. Once the <b>DPN_MSGID_CREATE_PLAYER</b>
message handler returns, the player context value is set. For each subsequent
message associated with that player, the player context value will be the same
value that was set by the <b>DPN_MSGID_CREATE_PLAYER</b> message handler. You
can modify the contents of the associated data structure, but you cannot change
the player context value itself.</p>

<p class=Ne>&nbsp;</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[Visual Basic]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>This topic pertains only to
applications written in C++.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<h3 style='page-break-after:avoid'>Managing Player Context Data</h3>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>While player context values are
fairly straightforward to handle, there are a couple of issues that you need to
be careful with.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>The player context value
provides you with a quick way to obtain a valid memory address that will
presumably be accessed each time a message arrives. However, you must be
careful that different parts of your application do not access the data at the
same time. Microsoft<span style='font-size:7.0pt'>�</span> DirectPlay<span
style='font-size:7.0pt'>�</span> serializes messages associated with a
particular player, which guarantees that you will never be handling two
messages from the same player at the same time. As long as you only access the
data structure from your callback message handler, you can safely access the
structure. However, most applications will need to access player data outside
the message handler.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>If your application accesses the
data outside the callback message handler, you must prevent concurrent access
by providing some sort of global mechanism to lock the structure. Even if your
application does not require such locking in the early stages of development,
you should assume that locking will eventually be required, and build it in
from the beginning. If your player context values that are indexes into an
array, you should also make sure that you read and update that array safely.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Don't deallocate a player's data
structure prematurely. When a player leaves the game, you will normally want to
deallocate their data structure and free the associated memory. However, be
careful about deallocating the structure as soon as you receive a <b>DPN_MSGID_DESTROY_PLAYER</b>
message. If your application accesses that structure outside the callback
message handler, that data may still be in use when the message arrives. If you
simply deallocate the structure as soon as the message arrives, you may cause other
parts of your application to fail.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>To avoid prematurely
deallocating the structure, you should not only provide an application-level
locking mechanism, you should also implement some sort of reference counting.
Increment this reference count when you create the structure, and every time you
use it. Decrement the reference count every time you have finished with the
structure, including in your <b>DPN_MSGID_DESTROY_PLAYER </b>message handler.
As long as the reference count is non-zero, some part of your application is
accessing the structure. Do not deallocate the structure until the reference
count drops to zero.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[Visual Basic]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>This topic pertains only to
applications written in C++.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<h2 style='page-break-after:avoid'>Implementing a Lobby Client</h2>

<p class=MsoNormal style='margin-bottom:6.0pt'>A lobby client is an application
that resides on a user's computer. It typically serves as a link between a game
application on the user's computer and a lobby server on a remote computer.
However, lobby clients can also function as stand-alone applications. For
instance, they can be used to arrange a game session among the users of a
particular LAN subnet.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Lobby clients typically consist
of three primary components that handle the following tasks:</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Communicating with the outside
world, either a lobby server or other lobby clients.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Communicating with the user,
typically through a graphical user interface (GUI).</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Communicating with Microsoft</span><span
style='font-size:7.0pt;font-family:"Times New Roman",serif'>�</span><span
style='font-family:"Times New Roman",serif'> DirectPlay</span><span
style='font-size:7.0pt;font-family:"Times New Roman",serif'>�</span><span
style='font-family:"Times New Roman",serif'>.</span></p>

<p class=Le>&nbsp;</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>DirectPlay does not specify how
the first two items should be implemented. Lobby client vendors should use
whatever approach is suitable to their product. What DirectPlay provides is a
standard API that a lobby client can use to communicate with DirectPlay, and
through DirectPlay with the user's lobbyable game applications.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>This section discusses the
following essential details of lobby client implementation. </p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Initializing a Lobby Client</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Launching a Lobbied Application</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Implementing a Lobby Client
Message Handler</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Communicating with a Lobbied
Application</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Closing Down a Lobby Client</span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'>See the LobbyClient sample
application for a fully implemented example of a simple lobby client.</p>

<h3 style='page-break-after:avoid'>Initializing a Lobby Client</h3>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>Lobby clients are either
launched by a lobby server or directly by a user. Once a lobby client is
launched, it must be initialized before it can launch an application.
Initialization involves the following tasks.</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Call <b>CoCreateInstance</b> to
create a lobby client object (CLSID_DirectPlay8LobbyClient). Use the <i>riid</i>
parameter to request a <b>IDirectPlay8LobbyClient</b> interface (<b>IID_IDirectPlay8LobbyClient)</b>.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Call the lobby client's <b>IDirectPlay8LobbyClient::Initialize</b>
method. Pass the method a pointer to your lobby client's callback message
handler. </span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Use the <b>IDirectPlay8LobbyClient::EnumLocalPrograms</b>
method to enumerate the lobbyable applications on the user's system.</span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'>The first two steps create the
lobby client object, and set up a communication link between that object and
your lobby client. The final step determines what lobbyable applications are
available on the user's system. You need this information in order to launch
the selected application. </p>

<p class=MsoNormal style='margin-bottom:6.0pt'>The following code sample
illustrates how to enumerate local applications. It is a simplified version of
the <b>EnumRegisteredApplications</b> function in the SDK's LobbyClient sample.
Error handling and dialog-box-related code has been deleted for clarity. See
the LobbyClient sample in the SDK for the complete code.</p>

<p class=Ex>HRESULT EnumRegisteredApplications()</p>

<p class=Ex>{</p>

<p class=Ex>��� HRESULT hr;</p>

<p class=Ex>��� DWORD�� dwSize���� = 0;</p>

<p class=Ex>��� DWORD�� dwPrograms = 0;</p>

<p class=Ex>��� DWORD�� iProgram;</p>

<p class=Ex>��� BYTE*�� pData�� = NULL;</p>

<p class=Ex>&nbsp;</p>

<p class=Ex>//g_pLobbyClient is a pointer to an IDirectPlay8LobbyClient
interface</p>

<p class=Ex>//Start with a NULL data buffer. The required buffer size is</p>

<p class=Ex>//returned through dwSize.</p>

<p class=Ex>� hr = g_pLobbyClient-&gt;EnumLocalPrograms( NULL, pData,
&amp;dwSize, &amp;dwPrograms, 0 );</p>

<p class=Ex>&nbsp;</p>

<p class=Ex>� if( dwSize == 0 )</p>

<p class=Ex>� {</p>

<p class=Ex>//No registered applications.</p>

<p class=Ex>� }</p>

<p class=Ex>//Set the data buffer to the appropriate size</p>

<p class=Ex>� pData = new BYTE[dwSize];</p>

<p class=Ex>� hr = g_pLobbyClient-&gt;EnumLocalPrograms( NULL, pData,
&amp;dwSize, &amp;dwPrograms, 0 )</p>

<p class=Ex>&nbsp;</p>

<p class=Ex>//Cast the returned data to the appropriate structure type</p>

<p class=Ex>� DPL_APPLICATION_INFO* pAppInfo = (DPL_APPLICATION_INFO*) pData;</p>

<p class=Ex>&nbsp;</p>

<p class=Ex>//Enumerate the names of the registered applications</p>

<p class=Ex>� for( iProgram=0; iProgram&lt;dwPrograms; iProgram++ )</p>

<p class=Ex>� {</p>

<p class=Ex>��� TCHAR strAppName[MAX_PATH];</p>

<p class=Ex>��� DXUtil_ConvertWideStringToGeneric( strAppName,
pAppInfo-&gt;pwszApplicationName );</p>

<p class=Ex>&nbsp;</p>

<p class=Ex>� }</p>

<p class=Ex>� SAFE_DELETE_ARRAY( pData );</p>

<p class=Ex>� return S_OK;</p>

<p class=Ex>}</p>

<p class=Ex>&nbsp;</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[Visual Basic]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>Lobby clients are either
launched by a lobby server or directly by a user. Once a lobby client is
launched, it must be initialized before it can launch an application.
Initialization involves the following tasks.</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Create a <b>DirectPlay8LobbyClient</b>
object.</span></p>

<p class=Lb1><span style='font-family:"Times New Roman",serif'>Create a <b>DirectPlay8LobbyEvent</b>
object. The <b>DirectPlay8LobbyEvent</b> object is essentially a message
handler that receives messages directly from the lobby client object, and
indirectly from the application. It is not provided by Microsoft</span><span
style='font-size:7.0pt;font-family:"Times New Roman",serif'>�</span><span
style='font-family:"Times New Roman",serif'> DirectPlay</span><span
style='font-size:7.0pt;font-family:"Times New Roman",serif'>�</span><span
style='font-family:"Times New Roman",serif'> and must be implemented by your
application. </span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� You must register this object
with DirectPlay by calling <b>DirectPlay8LobbyClient.RegisterMessageHandler</b>.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Use the <b>DirectPlay8LobbyClient.GetLocalProgram</b>
method to enumerate the lobbyable applications on the user's system.</span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'>The first two steps create the
lobby client object, and set up a communication link between that object and
your lobby client. The final step determines what lobbyable applications are
available on the user's system. You need this information in order to launch
the selected application. </p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>You should store the application
GUIDs of the registered applications because you need them to launch the
application. </p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Depending on the design of your
lobby client, you may also want to do one or more of the following tasks.</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Perform any initialization that
is not related to Microsoft</span><span style='font-size:7.0pt;font-family:
"Times New Roman",serif'>�</span><span style='font-family:"Times New Roman",serif'>
DirectPlay</span><span style='font-size:7.0pt;font-family:"Times New Roman",serif'>�</span><span
style='font-family:"Times New Roman",serif'>, such as establishing a link with
the lobby server.</span></p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Create a DirectPlay peer or
DirectPlay client object (CLSID_DirectPlay8Peer or CLSID_DirectPlay8Client,
respectively).</span></p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[Visual Basic]</p>

</div>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Create a <b>DirectPlay8Peer</b>
or <b>DirectPlay8Client</b> object.</span></p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Use the peer or client object's
enumeration methods to enumerate available service providers, adapters, and so
on.</span></p>

<h3 style='page-break-after:avoid'>Launching a Lobbied Application</h3>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>Once the user has selected an
application, and your lobby client has verified that it has been registered on
the user's system, you can launch the application. To do so, call <b>IDirectPlay8LobbyClient::ConnectApplication</b>.
The first parameter is a <b>DPL_CONNECT_INFO</b> structure that contains a
variety of information needed to launch the application including the
following:</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� The GUID that identifies the
application.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� The connection settings,
including the user's Microsoft</span><span style='font-size:7.0pt;font-family:
"Times New Roman",serif'>�</span><span style='font-family:"Times New Roman",serif'>
DirectPlay</span><span style='font-size:7.0pt;font-family:"Times New Roman",serif'>�</span><span
style='font-family:"Times New Roman",serif'> address. See DirectPlay Addressing
for a discussion of DirectPlay addresses.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Whether the application will be
a host.</span></p>

<p class=Le>&nbsp;</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>The <b>IDirectPlay8LobbyClient::ConnectApplication</b>
method returns an application handle that is used to identify the application
in all further communication. Once the application has launched and the
connection successfully established, your message handler receives a
DPL_MESSAGE_CONNECT message.</p>

<p class=Ns><span style='font-family:"Times New Roman",serif'>&nbsp;</span></p>

<p class=Nh>Note</p>

<p class=Np1>Your message handler may receive the DPL_MESSAGE_CONNECT before
the <b>IDirectPlay8LobbyClient::ConnectApplication</b> method has confirmed the
connection by returning a success code. Your message handler should be prepared
to handle the message even if the method has not yet returned.</p>

<p class=Ne>&nbsp;</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[Visual Basic]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>Once the user has selected an
application, and your lobby client has verified that it has been registered on
the user's system, you can launch the application. To do so, call <b>DirectPlay8LobbyClient.ConnectApplication</b>.
The first parameter is a <b>DPL_CONNECT_INFO</b> structure that contains a
variety of information needed to launch the application including the
following:</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� The GUID that identifies the
application.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� The connection settings,
including the user's Microsoft</span><span style='font-size:7.0pt;font-family:
"Times New Roman",serif'>�</span><span style='font-family:"Times New Roman",serif'>
DirectPlay</span><span style='font-size:7.0pt;font-family:"Times New Roman",serif'>�</span><span
style='font-family:"Times New Roman",serif'> address. See DirectPlay Addressing
for a discussion of DirectPlay addresses.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Whether the application will be
a host.</span></p>

<p class=Le>&nbsp;</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>The <b>DirectPlay8LobbyClient.ConnectApplication</b>
method returns an application handle that is used to identify the application
in all further communication. Once the application has launched and the
connection successfully established, DirectPlay will call your message handlers
<b>DirectPlay8LobbyEvent.Connect</b> method. </p>

<p class=Ns><span style='font-family:"Times New Roman",serif'>&nbsp;</span></p>

<p class=Nh>Note</p>

<p class=Np1>Your message handler's <b>DirectPlay8LobbyEvent.Connect</b> method
may be called before the <b>DirectPlay8LobbyClient.ConnectApplication</b>
method has confirmed the connection by returning a success code. Your message
handler should be prepared to handle the message even if the method has not yet
returned.</p>

<p class=Ne>&nbsp;</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<h3 style='page-break-after:avoid'>Implementing a Lobby Client Message Handler</h3>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>The message handler is a
callback function that is used by the lobby client object to communicate with
the lobby client. The lobby client message handler has three parameters that
pass in the following information.</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� A message ID that indicates the
message type.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� A pointer to a message data
block. You must cast this parameter to the structure that is used by the
particular message.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� A pointer to an optional
application-defined user-context data block. </span></p>

<p class=Le>&nbsp;</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>The user context value is
defined by the lobby client when it calls <b>IDirectPlay8LobbyClient::Initialize</b>.
It can be used for such purposes as differentiating between messages that are
sent from different objects. See <b>PFNDPNMESSAGEHANDLER</b> for a complete
description the message handler function.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Your message handler must be
able to handle the following five lobby client-specific messages.</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� <b>DPL_MESSAGE_CONNECT</b></span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� <b>DPL_MESSAGE_CONNECTION_SETTINGS</b></span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� <b>DPL_MESSAGE_DISCONNECT</b></span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� <b>DPL_MESSAGE_RECEIVE</b></span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� <b>DPL_MESSAGE_SESSION_STATUS</b></span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Most of these messages are
generated by the lobby client object in response to changes in the game status,
or when the lobby client requests information. The exception is <b>DPL_MESSAGE_RECEIVE</b>.
This message is used to pass data directly from the game application to the
lobby client.</p>

<p class=Ns><span style='font-family:"Times New Roman",serif'>&nbsp;</span></p>

<p class=Nh>Note</p>

<p class=Np1>Microsoft<span style='font-size:7.0pt'>�</span> DirectPlay<span
style='font-size:7.0pt'>�</span> message handlers must be written to work
properly in a multithreaded environment, or your application may not function
well. </p>

<h4 style='page-break-after:avoid'>DPL_MSGID_CONNECT</h4>

<p class=MsoNormal style='margin-bottom:6.0pt'>This message is sent by the
lobby client following the launch of a lobbyable application. The message
indicates that the application has been successfully connected. The associated <b>DPL_MESSAGE_CONNECT
</b>structure holds a variety of information, including:</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� A connection ID. Use this ID
when your lobby client needs to send data to the application with <b>IDirectPlay8LobbyClient::Send</b>,
or release the connection with <b>IDirectPlay8LobbyClient::ReleaseApplication</b>.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Lobby connection data.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� An optional connection context
value. </span></p>

<h4 style='page-break-after:avoid'>DPL_MSGID_CONNECTION_SETTINGS</h4>

<p class=MsoNormal style='margin-bottom:6.0pt'>This message is sent by
DirectPlay whenever an associated lobbyable application calls its <b>IDirectPlay8LobbiedApplication::SetConnectionSettings</b>
method to modify the session connections. The associated <b>DPL_MESSAGE_CONNECTION_SETTINGS</b>
structure contains the updated connection information.</p>

<h4 style='page-break-after:avoid'>DPL_MSGID_DISCONNECT</h4>

<p class=MsoNormal style='margin-bottom:6.0pt'>This message is sent when the
lobbyable application disconnects from the session by calling <b>IDirectPlay8LobbiedApplication::Close</b>.
Your lobby client application should delete the connection from its list and
free any data that is associated with the application.</p>

<h4 style='page-break-after:avoid'>DPL_MSGID_RECEIVE</h4>

<p class=MsoNormal style='margin-bottom:6.0pt'>This message enables an
application to pass data to the lobby client. DirectPlay passes the data block
from the application to the lobby client in a <b>DPL_MESSAGE_RECEIVE</b>
structure. It is up to the lobby client to process the data.</p>

<h4 style='page-break-after:avoid'>DPL_MSGID_SESSION_STATUS</h4>

<p class=MsoNormal style='margin-bottom:6.0pt'>This message is sent by
DirectPlay whenever one of the following six changes in the session's status
occurs. </p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� The session is connected.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� The session could not connect.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� The session has been
disconnected.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� The session has been terminated.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� The session host has migrated.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� This computer has become the
session host.</span></p>

<p class=Le>&nbsp;</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>The type of status change is
indicated by the value of the dwStatus field in the associated <b>DPL_MESSAGE_SESSION_STATUS</b>
structure.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>For more information, see A
Sample Lobby Client Message Handler.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[Visual Basic]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>The message handler is a <b>DirectPlay8LobbyEvent</b>
object, that receives messages directly from the lobby client object, and
indirectly from the application. It is not provided by DirectPlay and must be
implemented by your application. </p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Your message handler must
implement all of the following methods:</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� <b>DirectPlay8LobbyEvent.Connect</b></span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� <b>DirectPlay8LobbyEvent.ConnectionSettings</b></span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� <b>DirectPlay8LobbyEvent.Disconnect</b></span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� <b>DirectPlay8LobbyEvent.Receive</b></span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� <b>DirectPlay8LobbyEvent.SessionStatus</b></span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Most of these methods are called
by DirectPlay in response to changes in the game status, or when the lobby
client requests information. The exception is <b>DirectPlay8LobbyEvent.Receive</b>.
This method is called to pass data directly from the game application to the
lobby client.</p>

<h4 style='page-break-after:avoid'>DirectPlay8LobbyEvent.Connect</h4>

<p class=MsoNormal style='margin-bottom:6.0pt'>This method is called by
DirectPlay following the launch of a lobbyable application. The message
indicates that the application has been successfully connected. The associated <b>DPL_MESSAGE_CONNECT
</b>type holds a variety of information, including:</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� A connection ID. Use this ID
when your lobby client needs to send data to the application with <b>DirectPlay8LobbyClient.Send</b>,
or release the connection with <b>DirectPlay8LobbyClient.ReleaseApplication</b>.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Lobby connection data.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� An optional connection context
value. </span></p>

<h4 style='page-break-after:avoid'>DirectPlay8LobbyEvent.ConnectionSettings</h4>

<p class=MsoNormal style='margin-bottom:6.0pt'>This message is called by
DirectPlay whenever an associated lobbyable application calls its <b>DirectPlay8LobbiedApplication.SetConnectionSettings</b>
method to modify the session connections. The associated <b>DPL_MESSAGE_CONNECTION_SETTINGS</b>
type contains the updated connection information.</p>

<h4 style='page-break-after:avoid'>DirectPlay8LobbyEvent.Disconnect</h4>

<p class=MsoNormal style='margin-bottom:6.0pt'>This message is sent when the
lobbyable application disconnects from the session by calling <b>DirectPlay8LobbiedApplication.Close</b>.
Your lobby client application should delete the connection from its list and
free any data that is associated with the application.</p>

<h4 style='page-break-after:avoid'>DirectPlay8LobbyEvent.Receive</h4>

<p class=MsoNormal style='margin-bottom:6.0pt'>This message enables an
application to pass data to the lobby client by calling <b>DirectPlay8LobbiedApplication.Send</b>.
DirectPlay passes the data block from the application to the lobby client in a <b>DPL_MESSAGE_RECEIVE</b>
type. It is up to the lobby client to process the data.</p>

<h4 style='page-break-after:avoid'>DirectPlay8LobbyEvent.SessionStatus</h4>

<p class=MsoNormal style='margin-bottom:6.0pt'>This message is sent by
DirectPlay whenever one of the following six changes in the session's status
occurs. </p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� The session is connected.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� The session could not connect.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� The session has been
disconnected.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� The session has been terminated.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� The session host has migrated.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� This computer has become the
session host.</span></p>

<p class=Le>&nbsp;</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>The type of status change is
indicated by the value of the method's <i>status</i> parameter.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>For more information, see A
Sample Lobby Client Message Handler.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<h4 style='page-break-after:avoid'>A Sample Lobby Client Message Handler</h4>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>The following code is a
simplified version of the message handler from the SDK's LobbyClient sample.
Error handling code has been removed for clarity. See the sample for a complete
version.</p>

<p class=Ex>HRESULT WINAPI DirectPlayLobbyMessageHandler( PVOID pvUserContext, </p>

<p class=Ex>��������������������������������������������� DWORD dwMessageId, </p>

<p class=Ex>��������������������������������������������� PVOID pMsgBuffer )</p>

<p class=Ex>{</p>

<p class=Ex>� switch( dwMessageId )</p>

<p class=Ex>� {</p>

<p class=Ex>��� case DPL_MSGID_DISCONNECT:</p>

<p class=Ex>��� {</p>

<p class=Ex>����� PDPL_MESSAGE_DISCONNECT pDisconnectMsg;</p>

<p class=Ex>����� pDisconnectMsg = (PDPL_MESSAGE_DISCONNECT)pMsgBuffer;</p>

<p class=Ex>&nbsp;</p>

<p class=Ex>����� // Free any data associated with the application and</p>

<p class=Ex>����� // Remove the connection from the list</p>

<p class=Ex>����� break;</p>

<p class=Ex>��� }</p>

<p class=Ex>��� case DPL_MSGID_RECEIVE:</p>

<p class=Ex>��� {</p>

<p class=Ex>����� PDPL_MESSAGE_RECEIVE pReceiveMsg;</p>

<p class=Ex>����� pReceiveMsg = (PDPL_MESSAGE_RECEIVE)pMsgBuffer;</p>

<p class=Ex>&nbsp;</p>

<p class=Ex>����� // The lobby application sent data. Process the data and</p>

<p class=Ex>����� // Respond appropriately</p>

<p class=Ex>����� break;</p>

<p class=Ex>��� }</p>

<p class=Ex>��� case DPL_MSGID_SESSION_STATUS:</p>

<p class=Ex>��� {</p>

<p class=Ex>����� PDPL_MESSAGE_SESSION_STATUS pStatusMsg;</p>

<p class=Ex>����� pStatusMsg = (PDPL_MESSAGE_SESSION_STATUS)pMsgBuffer;</p>

<p class=Ex>&nbsp;</p>

<p class=Ex>����� switch( pStatusMsg-&gt;dwStatus )</p>

<p class=Ex>����� {</p>

<p class=Ex>������� case DPLSESSION_CONNECTED: //Session connected</p>

<p class=Ex>��������� break;</p>

<p class=Ex>������� case DPLSESSION_COULDNOTCONNECT: //Session could not
connect</p>

<p class=Ex>��������� break;</p>

<p class=Ex>������� case DPLSESSION_DISCONNECTED: //Session disconnected</p>

<p class=Ex>��������� break;</p>

<p class=Ex>������� case DPLSESSION_TERMINATED: //Session terminated</p>

<p class=Ex>��������� break;</p>

<p class=Ex>������� case DPLSESSION_HOSTMIGRATED: //Host migrated</p>

<p class=Ex>��������� break;</p>

<p class=Ex>������� case DPLSESSION_HOSTMIGRATEDHERE: //Host migrated here</p>

<p class=Ex>��������� break;</p>

<p class=Ex>����� }</p>

<p class=Ex>����� case DPL_MSGID_CONNECTION_SETTINGS:</p>

<p class=Ex>����� {</p>

<p class=Ex>������� PDPL_MESSAGE_CONNECTION_SETTINGS pConnectionStatusMsg;</p>

<p class=Ex>������� pConnectionStatusMsg =
(PDPL_MESSAGE_CONNECTION_SETTINGS)pMsgBuffer;</p>

<p class=Ex>������� // The application has changed the connection settings.� </p>

<p class=Ex>������� break;</p>

<p class=Ex>����� }</p>

<p class=Ex>� }</p>

<p class=Ex>� return S_OK;</p>

<p class=Ex>}</p>

<p class=Ex>&nbsp;</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[Visual Basic]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>This topic pertains only to
applications written in C++.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<h3 style='page-break-after:avoid'>Communicating with a Lobbied Application</h3>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>Much of the lobby client's
interaction with an associated application is indirect. The lobby client does
something that affects the application, and Microsoft<span style='font-size:
7.0pt'>�</span> DirectPlay<span style='font-size:7.0pt'>�</span> sends an
appropriate message, and vice versa. For instance, if the lobby client changes
the connection settings, DirectPlay notifies the application and provides the
new settings. However, the <b>IDirectPlay8LobbyClient::Send</b> method enables
the lobby client to send a message directly to the application. DirectPlay
passes the data to the application without modification. It is the
responsibility of the application to process that data.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>The lobbied application can also
send data directly to the lobby client. The data is passed to the lobby
client's message handler with a DPL_MSGID_RECEIVE message. DirectPlay passes
the data to the lobby client without modification. It is up to the lobby client
to process the data.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[Visual Basic]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>Much of the lobby client's
interaction with an associated application is indirect. The lobby client does
something that affects the application, and Microsoft<span style='font-size:
7.0pt'>�</span> DirectPlay<span style='font-size:7.0pt'>�</span> sends an
appropriate message, and vice versa. For instance, if the lobby client changes
the connection settings, DirectPlay notifies the application and provides the
new settings. However, the <b>DirectPlay8LobbyClient.Send</b> method enables
the lobby client to send a message directly to the application. DirectPlay
passes the data to the application without modification. It is the
responsibility of the application to process that data.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>The lobbied application can also
send data directly to the lobby client. DirectPlay transmits the data by
calling the lobby client message handler's <b>DirectPlay8LobbyEvent.Receive</b>
method. DirectPlay passes the data to the lobby client without modification. It
is up to the lobby client to process the data.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<h3 style='page-break-after:avoid'>Closing Down a Lobby Client</h3>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>When you are ready to close the
session, disconnect the application by calling <b>IDirectPlay8LobbyClient::ReleaseApplication</b>.
The application receives a <b>DPL_MSGID_DISCONNECT</b> message.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>After releasing the application,
perform any cleanup that is necessary, and close the session by calling <b>IDirectPlay8LobbyClient::Close</b>.
You should then free the lobby client object by calling <b>IDirectPlay8LobbyClient::Release</b>.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[Visual Basic]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>When you are ready to close the
session, disconnect the application by calling <b>DirectPlay8LobbyClient.ReleaseApplication</b>.
Microsoft<span style='font-size:7.0pt'>�</span> DirectPlay<span
style='font-size:7.0pt'>�</span> will call notification by calling its message
handler's <b>DirectPlay8LobbyEvent.Disconnect</b> method.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>After releasing the application,
perform any cleanup that is necessary, and close the session by calling <b>DirectPlay8LobbyClient.Close</b>.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<h2 style='page-break-after:avoid'>Implementing a Lobbyable Application</h2>

<p class=MsoNormal style='margin-bottom:6.0pt'>A lobbyable application must be
designed to work properly with a lobby client. While a lobby client can launch
any application, only <i>lobby-launched</i> applications can receive messages
from Microsoft<span style='font-size:7.0pt'>�</span> DirectPlay<span
style='font-size:7.0pt'>�</span> and from the lobby client. To be lobby
launched, an application must be appropriately registered, and it must be able
to use a DirectPlay lobbied application object to communicate with DirectPlay
and the lobby client.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>This section discusses how to
implement lobbyable applications.</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Registering a Lobbyable
Application</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Handling Lobby Launching</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Implementing a Lobbied
Application Callback Message Handler</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Communicating with a Lobby
Client</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Closing Down a Lobbied
Application</span></p>

<h3 style='page-break-after:avoid'>Registering a Lobbyable Application</h3>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>A lobbyable application must be
registered before it can be lobby launched. This registration needs to be done
only once and is typically handled by the application's setup procedure. Do not
attempt to modify the registry directly to register an application as
lobbyable. Instead, do the following:</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Call <b>CoCreateInstance</b> to
create a lobbied application object (CLSID_DirectPlay8LobbiedApplication). Set
the <i>riid</i> parameter to IID_IDirectPlay8LobbiedApplication to request an <b>IDirectPlay8LobbiedApplication</b>
interface.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Call <b>IDirectPlay8LobbiedApplication::RegisterProgram</b>.This
method takes the information and creates appropriate registry keys and values.</span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'>You must provide <b>IDirectPlay8LobbiedApplication::RegisterProgram</b>
with a variety of information, including the following:</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[Visual Basic]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>A lobbyable application must be
registered before it can be lobby launched. This registration needs to be done
only once and is typically handled by the application's setup procedure. Do not
attempt to modify the registry directly to register an application as
lobbyable. Instead, do the following:</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Create a
DirectPlay8LobbiedApplication object.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Call <b>DirectPlay8LobbiedApplication.RegisterProgram</b>.This
method takes the information and creates appropriate registry keys and values.</span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'>You must provide <b>DirectPlay8LobbiedApplication.RegisterProgram</b>
with a variety of information, including the following:</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� A GUID that is used to identify
the application.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� A friendly name for the
application.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� The location and name of the
application's executable file.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� The location and name of an
optional <i>launcher</i> application.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Any command-line arguments that
need to be passed to the executable file when it is launched.</span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Instead of launching the game
application, Microsoft<span style='font-size:7.0pt'>�</span> DirectPlay<span
style='font-size:7.0pt'>�</span> launches a launcher application. The launcher
application then launches the game. Launcher applications can be used, for
example, as an anti-piracy measure.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>To unregister a registered
program, call <b>IDirectPlay8LobbiedApplication::UnregisterProgram</b>. This
method removes the registry entries created by <b>IDirectPlay8LobbiedApplication::RegisterProgram</b>.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[Visual Basic]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>To unregister a registered
program, call <b>DirectPlay8LobbiedApplication.UnregisterProgram</b>. This
method removes the registry entries created by <b>DirectPlay8LobbiedApplication.RegisterProgram</b>.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<h3 style='page-break-after:avoid'>Handling Lobby Launching</h3>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>The first thing your lobbyable
application should do when it is launched is to create and initialize a
Microsoft<span style='font-size:7.0pt'>�</span> DirectPlay<span
style='font-size:7.0pt'>�</span> lobbied application object. To do this,
perform the following tasks.</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Call <b>CoCreateInstance</b> to
create a lobbied application object (CLSID_DirectPlay8LobbiedApplication). Set
the <i>riid</i> parameter to IID_IDirectPlay8LobbiedApplication to request an <b>IDirectPlay8LobbiedApplication</b>
interface.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Call <b>IDirectPlay8LobbiedApplication::Initialize</b>
to initialize the lobbied application object. Pass the object a pointer to your
lobbied application callback message handler.</span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Next, determine whether your
application was lobby launched. If so, your application needs to set up a
communication channel with DirectPlay so that you can effectively manage the
session. Do the following to detect whether your application was lobby launched.</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� When the <b>IDirectPlay8LobbiedApplication::Initialize</b>
method returns, examine the <i>pdpnhConnection</i> parameter. If this parameter
is set to a valid connection handle, the game was lobby launched.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Examine the DPL_MSGID_CONNECT
message you receive through your message handler. This message carries with it
a variety of information, including the ID that you use to send messages to the
lobby client.</span></p>

<p class=Ns><span style='font-family:"Times New Roman",serif'>&nbsp;</span></p>

<p class=Nh>Note</p>

<p class=Np1>Your message handler may receive the DPL_MSGID_CONNECT message
before the <b>IDirectPlay8LobbiedApplication::Initialize</b> method returns.
Your message handler should be prepared to handle the message appropriately.</p>

<p class=Ne>&nbsp;</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>If your application was not
lobby launched, you can indicate that your application is available to lobby
clients for connection by calling <b>IDirectPlay8LobbiedApplication::SetAppAvailable</b>.
This method is typically called when the application has been launched by the
user. However, it can also be used if the user has closed one session but the
application is still running and available for another session. In either case,
your message handler receives a DPL_MSGID_CONNECT message when the lobby client
connects your application to a session.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[Visual Basic]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>The first thing your lobbyable
application should do when it is launched is to create and initialize a
Microsoft<span style='font-size:7.0pt'>�</span> DirectPlay<span
style='font-size:7.0pt'>�</span> lobbied application object. To do this,
perform the following tasks.</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Create a <b>DirectPlay8LobbiedApplication</b>
object.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Create a <b>DirectPlay8LobbyEvent</b>
message handler object</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Register the message handler
object by calling <b>DirectPlay8LobbiedApplication.RegisterMessageHandler</b>.</span></p>

<p class=Le>&nbsp;</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>If the application was
lobby-launched, DirectPlay will call your <b>DirectPlay8LobbyEvent.Connect</b>
method. The <i>dlNotify</i> parameter will contain a <b>DPL_MESSAGE_CONNECT</b>
type with connection information. such as address objects for the members of
the session.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>If your application was not
lobby launched, you can indicate that your application is available to lobby
clients for connection by calling <b>DirectPlay8LobbiedApplication.SetAppAvailable</b>.
This method is typically called when the application has been launched by the
user. However, it can also be used if the user has closed one session but the
application is still running and available for another session. In either case,
DirectPlay will call your message handler's <b>DirectPlay8LobbyEvent.Connect</b>
method when the lobby client connects your application to a session.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>The following sample code
illustrates how to initialize a lobbied application, and how to detect whether
an application was lobby launched. It is a simplified version of the <b>InitDirectPlay</b>
function used by the SDK's SimplePeer application. Refer to that sample
application for the complete code. In particular, error-handling code has been
deleted for clarity. The <i>g_bWasLobbyLaunched</i> variable is a global
variable that is set to TRUE if the application was lobby launched.</p>

<p class=Ex>HRESULT InitDirectPlay()</p>

<p class=Ex>{</p>

<p class=Ex>� DPNHANDLE hLobbyLaunchedConnection = NULL;</p>

<p class=Ex>� HRESULT hr;</p>

<p class=Ex>&nbsp;</p>

<p class=Ex>� // Create IDirectPlay8LobbiedApplication</p>

<p class=Ex>� hr = CoCreateInstance( CLSID_DirectPlay8LobbiedApplication, NULL,
</p>

<p class=Ex>������������������������ CLSCTX_INPROC_SERVER,</p>

<p class=Ex>������������������������ IID_IDirectPlay8LobbiedApplication, </p>

<p class=Ex>������������������������ (LPVOID*) &amp;g_pLobbiedApp );</p>

<p class=Ex>&nbsp;</p>

<p class=Ex>� // Initialize IDirectPlay8LobbiedApplication</p>

<p class=Ex>� hr = g_pLobbiedApp-&gt;Initialize( NULL,</p>

<p class=Ex>��������������������������������� DirectPlayLobbyMessageHandler, </p>

<p class=Ex>��������������������������������� &amp;hLobbyLaunchedConnection,</p>

<p class=Ex>��������������������������������� 0 );</p>

<p class=Ex>� //Check for a valid connection handle. If it is non-NULL</p>

<p class=Ex>� //the application was lobby launched.</p>

<p class=Ex>� g_bWasLobbyLaunched = ( hLobbyLaunchedConnection != NULL );</p>

<p class=Ex>&nbsp;</p>

<p class=Ex>� return S_OK;</p>

<p class=Ex>}</p>

<p class=Ex>&nbsp;</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<h3 style='page-break-after:avoid'>Implementing a Lobbied Application Callback
Message Handler</h3>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>The message handler is a
callback function that is used by the lobbied application object to communicate
with a lobbied application. The lobbied application message handler has three
parameters that pass in the following information.</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� A message ID that indicates the
message type.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� A pointer to a message data
block. You must cast this parameter to the structure that is used by the
particular message.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� A pointer to an optional
application-defined user-context data block. </span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'>The user context value is
defined by the lobby client when it calls <b>IDirectPlay8LobbyClient::Initialize</b>.
It can be used for such purposes as differentiating between messages that are
sent from different objects. See <b>PFNDPNMESSAGEHANDLER</b> for a complete
description the message handler function.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Your message handler must to be
able to handle the following four lobbied application-specific messages.</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� <b>DPL_MESSAGE_CONNECT</b></span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� <b>DPL_MESSAGE_CONNECTION_SETTINGS</b></span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� <b>DPL_MESSAGE_DISCONNECT</b></span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� <b>DPL_MESSAGE_RECEIVE</b></span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Most of these messages are
generated by the lobbied application object in response to changes in the
connection, or when the lobbied application requests connection information.
The exception is <b>DPL_MESSAGE_RECEIVE</b>. This message is used to pass data
directly from the lobby client to the game application.</p>

<p class=Ns><span style='font-family:"Times New Roman",serif'>&nbsp;</span></p>

<p class=Nh>Note</p>

<p class=Np1>Microsoft<span style='font-size:7.0pt'>�</span> DirectPlay<span
style='font-size:7.0pt'>�</span> message handlers must be written to work
properly in a multithreaded environment, or your application may not function
well. </p>

<h4 style='page-break-after:avoid'>DPL_MSGID_CONNECT</h4>

<p class=MsoNormal style='margin-bottom:6.0pt'>This message is sent by the
lobbied application object when the lobby client calls <b>IDirectPlay8LobbyClient::ConnectApplication</b>
to connect an application to a session. The associated <b>DPL_MESSAGE_CONNECT </b>structure
includes the following information.</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� A connection ID. Use this ID
when your application needs to send data to the lobby client with <b>IDirectPlay8LobbiedApplication::Send</b>,
or update the session status with <b>IDirectPlay8LobbiedApplication::UpdateStatus</b>.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Lobby connection data.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� An optional connection context
value.</span></p>

<h4 style='page-break-after:avoid'>DPL_MSGID_CONNECTION_SETTINGS</h4>

<p class=MsoNormal style='margin-bottom:6.0pt'>DirectPlay sends this message
whenever an associated lobby client calls its <b>IDirectPlay8LobbyClient::SetConnectionSettings</b>
method to modify the session connections. The associated <b>DPL_MESSAGE_CONNECTION_SETTINGS</b>
structure contains the updated connection information.</p>

<h4 style='page-break-after:avoid'>DPL_MSGID_DISCONNECT</h4>

<p class=MsoNormal style='margin-bottom:6.0pt'>This message is sent when the
lobby client disconnects the application from the session by calling <b>IDirectPlay8LobbyClient::ReleaseApplication</b>.
Your application should delete the connection from its list, and free any data
that is associated with the session.</p>

<h4 style='page-break-after:avoid'>DPL_MSGID_RECEIVE</h4>

<p class=MsoNormal style='margin-bottom:6.0pt'>This message enables a lobby
client to pass data to an application. DirectPlay passes the data block from
the lobby client to the application in a <b>DPL_MESSAGE_RECEIVE</b> structure.
It is up to the application to process the data.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>For more information, see A
Sample Lobbied Application Message Handler.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[Visual Basic]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>The message handler is a <b>DirectPlay8LobbyEvent</b>
object, that receives messages directly from the lobby client object, and
indirectly from the application. It is not provided by Microsoft<span
style='font-size:7.0pt'>�</span> DirectPlay<span style='font-size:7.0pt'>�</span>
and must be implemented by your application. </p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Your message handler must
implement all of the following methods:</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� <b>DirectPlay8LobbyEvent.Connect</b></span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� <b>DirectPlay8LobbyEvent.ConnectionSettings</b></span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� <b>DirectPlay8LobbyEvent.Disconnect</b></span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� <b>DirectPlay8LobbyEvent.Receive</b></span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� <b>DirectPlay8LobbyEvent.SessionStatus</b></span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Most of these methods are called
by DirectPlay in response to changes in the game status, or when the lobbied
application requests information. The exception is <b>DirectPlay8LobbyEvent.Receive</b>.
This method is called to pass data directly from the lobby client to the game
application.</p>

<p class=Ns><span style='font-family:"Times New Roman",serif'>&nbsp;</span></p>

<h4 style='page-break-after:avoid'>DirectPlay8LobbyEvent.Connect</h4>

<p class=MsoNormal style='margin-bottom:6.0pt'>This method is called when the
lobby client calls <b>DirectPlay8LobbyClient.ConnectApplication</b> to connect
an application to a session. The associated <b>DPL_MESSAGE_CONNECT </b>type
holds a variety of information, including:</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� A connection ID. Use this ID
when your lobby client needs to send data to the application with <b>DirectPlay8LobbyClient.Send</b>,
or release the connection with <b>DirectPlay8LobbyClient.ReleaseApplication</b>.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Lobby connection data.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� An optional connection context
value. </span></p>

<p class=Lb1><span style='font-family:"Times New Roman",serif'>&nbsp;</span></p>

<h4 style='page-break-after:avoid'>DirectPlay8LobbyEvent.ConnectionSettings</h4>

<p class=MsoNormal style='margin-bottom:6.0pt'>DirectPlay calls this method
whenever an associated lobby client calls its <b>DirectPlay8LobbyClient.SetConnectionSettings</b>
method to modify the session connections. The associated <b>DPL_MESSAGE_CONNECTION_SETTINGS</b>
type contains the updated connection information.</p>

<h4 style='page-break-after:avoid'>DirectPlay8LobbyEvent.Disconnect</h4>

<p class=MsoNormal style='margin-bottom:6.0pt'>This message is sent when the
lobby client disconnects the application from the session by calling <b>DirectPlay8LobbyClient.ReleaseApplication</b>.
Your application should delete the connection from its list, and free any data
that is associated with the session.</p>

<h4 style='page-break-after:avoid'>DirectPlay8LobbyEvent.Receive</h4>

<p class=MsoNormal style='margin-bottom:6.0pt'>This message enables a lobby
client to pass data to an application. When the lobby client calls <b>DirectPlay8LobbyClient.Send</b>,
DirectPlay passes the data to the application by calling <b>DirectPlay8LobbyEvent.Receive</b>.
It is up to the application to process the data.</p>

<h4 style='page-break-after:avoid'>DirectPlay8LobbyEvent.SessionStatus</h4>

<p class=MsoNormal style='margin-bottom:6.0pt'>DirectPlay does not call this
method for lobbyable application message handlers. You must implement this
method, but it can simply return 0. </p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<h4 style='page-break-after:avoid'>A Sample Lobbied Application Message Handler</h4>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>The following code is a
simplified version of the message handler from the SDK's SimplePeer sample.
Error handling code has been removed for clarity. See the sample for a complete
version.</p>

<p class=Ex>HRESULT WINAPI DirectPlayLobbyMessageHandler( PVOID pvUserContext, </p>

<p class=Ex>��������������������������������������������� DWORD dwMessageId, </p>

<p class=Ex>��������������������������������������������� PVOID pMsgBuffer )</p>

<p class=Ex>{</p>

<p class=Ex>� switch( dwMessageId )</p>

<p class=Ex>� {</p>

<p class=Ex>��� case DPL_MSGID_CONNECT:</p>

<p class=Ex>��� {</p>

<p class=Ex>����� PDPL_MESSAGE_CONNECT pConnectMsg;</p>

<p class=Ex>����� pConnectMsg = (PDPL_MESSAGE_CONNECT)pMsgBuffer;</p>

<p class=Ex>&nbsp;</p>

<p class=Ex>����� // Connected. Start the session.</p>

<p class=Ex>����� break;</p>

<p class=Ex>��� }</p>

<p class=Ex>��� case DPL_MSGID_DISCONNECT:</p>

<p class=Ex>��� {</p>

<p class=Ex>����� PDPL_MESSAGE_DISCONNECT pDisconnectMsg;</p>

<p class=Ex>����� pDisconnectMsg = (PDPL_MESSAGE_DISCONNECT)pMsgBuffer;</p>

<p class=Ex>&nbsp;</p>

<p class=Ex>����� // Disconnected. Free any data associated with</p>

<p class=Ex>����� // the lobby client.</p>

<p class=Ex>����� break;</p>

<p class=Ex>��� }</p>

<p class=Ex>��� case DPL_MSGID_RECEIVE:</p>

<p class=Ex>��� {</p>

<p class=Ex>����� PDPL_MESSAGE_RECEIVE pReceiveMsg;</p>

<p class=Ex>����� pReceiveMsg = (PDPL_MESSAGE_RECEIVE)pMsgBuffer;</p>

<p class=Ex>&nbsp;</p>

<p class=Ex>����� // The lobby client sent data. Process the data and</p>

<p class=Ex>����� // respond appropriately.</p>

<p class=Ex>����� break;</p>

<p class=Ex>��� }</p>

<p class=Ex>&nbsp;</p>

<p class=Ex>��� case DPL_MSGID_CONNECTION_SETTINGS:</p>

<p class=Ex>��� {</p>

<p class=Ex>����� PDPL_MESSAGE_CONNECTION_SETTINGS pConnectionStatusMsg;</p>

<p class=Ex>����� pConnectionStatusMsg =
(PDPL_MESSAGE_CONNECTION_SETTINGS)pMsgBuffer;</p>

<p class=Ex>&nbsp;</p>

<p class=Ex>����� // The lobby client has changed the connection settings.� </p>

<p class=Ex>����� break;</p>

<p class=Ex>��� }</p>

<p class=Ex>� }</p>

<p class=Ex>� return S_OK;</p>

<p class=Ex>}</p>

<p class=Ex>&nbsp;</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[Visual Basic]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>This topic pertains only to
applications written in C++.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<h3 style='page-break-after:avoid'>Communicating with a Lobby Client</h3>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>Much of the lobbied
application's interaction with an associated lobby client is indirect. The
application does something that affects the lobby client, Microsoft<span
style='font-size:7.0pt'>�</span> DirectPlay<span style='font-size:7.0pt'>�</span>
sends an appropriate message, and vice versa. For instance, if the application
changes the connection settings, DirectPlay notifies the lobby client, and
provides the new settings. However, there are two methods that provide
information directly to the lobby client: <b>IDirectPlay8LobbiedApplication::UpdateStatus</b>
and <b>IDirectPlay8LobbiedApplication::Send</b>.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[Visual Basic]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>Much of the lobbied
application's interaction with an associated lobby client is indirect. The
application does something that affects the lobby client, Microsoft<span
style='font-size:7.0pt'>�</span> DirectPlay<span style='font-size:7.0pt'>�</span>
sends an appropriate message, and vice versa. For instance, if the application
changes the connection settings, DirectPlay notifies the lobby client, and
provides the new settings. However, there are two methods that provide
information directly to the lobby client: <b>DirectPlay8LobbiedApplication.UpdateStatus</b>
and <b>DirectPlay8LobbiedApplication.Send</b>.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>You must notify the lobby client
when any of the following changes in the game status take place.</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� The session is connected.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� The session could not connect.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� The session has been
disconnected.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� The session has been terminated.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� The session host has migrated.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� This computer has become the
session host.</span></p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>To notify the lobby client of
one of these status changes, call <b>IDirectPlayLobbiedApplication::UpdateStatus</b>,
and set the <i>dwStatus</i> parameter to the appropriate value. The lobby
client receives a DPL_MSGID_SESSION_STATUS message to notify it of the status
change.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>The <b>IDirectPlay8LobbiedApplication::Send</b>
method enables the application to send a message directly to the lobby client.
DirectPlay passes the data to the lobby client without modification. It is the
responsibility of the lobby client to process that data.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>The lobby client can also send
data directly to the application. The data is passed to the lobby client's
message handler with a DPL_MSGID_RECEIVE message. DirectPlay passes the data to
the application without modification. The lobby client must process the data.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[Visual Basic]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>To notify the lobby client of
one of these status changes, call <b>DirectPlay8LobbiedApplication.UpdateStatus</b>,
and set the <i>lStatus</i> parameter to the appropriate value. DirectPlay will
call the lobby client message handler's <b>DirectPlay8LobbyEvent.SessionStatus</b>
method to notify it of the status change.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>The <b>DirectPlay8LobbiedApplication.Send</b>
method enables the application to send a message directly to the lobby client.
DirectPlay passes the data to the lobby client without modification. It is the
responsibility of the lobby client to process that data.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>The lobby client can also send
data directly to the application. DirectPlay passes the data to the lobby
client's message handler by calling its <b>DirectPlay8LobbyEvent.Receive</b>
method. DirectPlay passes the data to the application without modification. The
lobby client must process the data.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<h3 style='page-break-after:avoid'>Closing Down a Lobbied Application</h3>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>To close a session, call <b>IDirectPlay8LobbiedApplication::Close</b>.
The lobby client receives a DPL_MSGID_DISCONNECT message to notify it of the
disconnection. If you want to keep the application running and connect to
another session, indicate that your application is available by calling <b>IDirectPlay8LobbiedApplication::SetAppAvailable</b>.
Otherwise, call <b>IDirectPlay8LobbiedApplication::Release</b> to free the
lobbied application object, and shut the application down.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[Visual Basic]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>To close a session, call <b>DirectPlay8LobbiedApplication.Close</b>.
Microsoft<span style='font-size:7.0pt'>�</span> DirectPlay<span
style='font-size:7.0pt'>�</span> calls the lobby client message handler's <b>DirectPlay8LobbyEvent.Disconnect</b>
method to notify it of the disconnection. If you want to keep the application
running and connect to another session, indicate that your application is
available by calling <b>DirectPlay8LobbiedApplication.SetAppAvailable</b>. </p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<h2 style='page-break-after:avoid'>Monitoring DirectPlay Network Traffic with
Netmon</h2>

<p class=MsoNormal style='margin-bottom:6.0pt'>During game development, you may
find it useful to monitor Microsoft<span style='font-size:7.0pt'>�</span>
DirectPlay<span style='font-size:7.0pt'>�</span> network traffic, especially
when trying understand bugs. The network monitor (netmon) is a standard utility
for analyzing network traffic. DirectPlay includes a set of parsers, that allow
you to use netmon to analyze four components of DirectPlay messaging: the
service provider layer, the transport layer, the session layer, and the voice
layer.</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� How Netmon Works With DirectPlay</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Configuring Netmon for
DirectPlay</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Capturing DirectPlay Network
Traffic</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Tips for Using Netmon with
DirectPlay</span></p>

<h3 style='page-break-after:avoid'>How Netmon Works With DirectPlay</h3>

<p class=MsoNormal style='margin-bottom:6.0pt'>The Microsoft<span
style='font-size:7.0pt'>�</span> DirectPlay<span style='font-size:7.0pt'>�</span>
protocol stack has three basic layers.</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� The voice and session layers
share the top level of the stack. Normal messaging passes through the session
layer, and voice-related messaging passes through the voice layer.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� The transport layer is the
middle of the stack. Both voice and session traffic passes through this layer,
which is responsible for such tasks as fragmentation and reassembly of messages
and retransmission of lost packets.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� The service provider layer is at
the bottom of the stack. All messaging is handled by this layer, which is
responsible for communicating with the network. For example, for TCP/IP
networking, the service provider uses the Winsock API to communicate with the
network stack. Netmon can only parse network traffic that is carried on an IP
or IPX service provider.</span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'>By installing the DirectPlay
parsers, you can use Netmon to analyze the network traffic as it passes through
any of these four layers. You can see all DirectPlay traffic by selecting the
service provider parser. However, by selecting one of the higher level parsers,
you can filter out traffic that may not be of interest.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>With the transport layer parser,
you see all voice and session traffic, but not low-level traffic such as
connection handshaking. Be aware that the transport layer breaks messages that
are longer than the network's Maximum Transfer Unit (MTU) into one or more
fragments.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>The session and voice layer
parsers allow you to analyze session and voice-related traffic separately. Both
of these parsers are aware of fragmentation, and notify the user, but cannot
parse fragmented packets.</p>

<h3 style='page-break-after:avoid'>Configuring Netmon for DirectPlay</h3>

<p class=MsoNormal style='margin-bottom:6.0pt'>If you have a Windows 2000
Server system, Netmon is already installed. For Windows 2000 Professional, you
must purchase a copy of Systems Management Server (SMS). See the Netmon
documentation for a general discussion of how to use Netmon. To configure Netmon
to handle Microsoft<span style='font-size:7.0pt'>�</span> DirectPlay<span
style='font-size:7.0pt'>�</span> traffic:</p>

<p class=Ln1>�� 1.� Copy Dp8parser.dll to the appropriate folder. The Netmon
root folder is normally installed in the \Winnt\System32 folder. If you have
installed SMS, the root folder will be called NetMonFull. For Windows 2000
Server, the root folder will be called NetMon. Depending on which version of
Netmon you are using, copy the parser DLL to either the ...\NetMonFull\Parsers,
or ...\NetMon\parsers folder.</p>

<p class=Ln1>�� 2.� Start Netmon</p>

<p class=Ln1>�� 3.� Set the adapter to capture from (Capture|Networks...|Local
Computer). Be sure to choose the adapter with the &quot;Dial-up
Connection&quot; property set to FALSE.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>You are now ready to start
capturing traffic.</p>

<h3 style='page-break-after:avoid'>Capturing DirectPlay Network Traffic</h3>

<p class=MsoNormal style='margin-bottom:6.0pt'>To start the capture process,
click the Start Capture button on the Netmon toolbar to open the capture view.
Initially, you will see all the traffic that is passing through your adapter.
You can filter that raw traffic stream to focus on only those packets that are
of interest. By installing the Microsoft<span style='font-size:7.0pt'>�</span>
DirectPlay<span style='font-size:7.0pt'>�</span> parsers, you essentially add
four DirectPlay-oriented filters to Netmon that allow you to filter everything
but DirectPlay traffic from your capture view.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>To select a filter:</p>

<p class=Ln1>�� 1.� Click the Edit Display Filter button on the Netmon toolbar.</p>

<p class=Ln1>�� 2.� Double-click &quot;Protocol == Any&quot;.</p>

<p class=Ln1>�� 3.� Click &quot;Disable All&quot;.</p>

<p class=Ln1>�� 4.� Under &quot;Disabled Protocols&quot;, double-click
DPLAYSESSION, DPLAYSP, DPLAYTRANSPORT, and DPLAYVOICE.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Click OK twice to return to the
capture view, and you are ready to start viewing DirectPlay traffic.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>You can also apply a filter to
the capture process itself, rather than to the capture view. This allows you,
for instance, to capture only IP packets with specified source and destination
ports. See the Netmon documentation for details.</p>

<h3 style='page-break-after:avoid'>Tips for Using Netmon with DirectPlay</h3>

<p class=MsoNormal style='margin-bottom:6.0pt'>Here are a few tips to using
Netmon with Microsoft<span style='font-size:7.0pt'>�</span> DirectPlay<span
style='font-size:7.0pt'>�</span>:</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� By default, Netmon only captures
1MB of the most recent traffic. You will probably want to increase this value
to at least 10-20 MB.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Netmon doesn't stream to the
hard drive, so all you can see is what is in the capture buffer. To stream
captured traffic to a hard drive, you will need to implement your own capturer.
See MSDN for details.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� By default, DirectPlay parsing
uses the [2302,2400]U{6073} port/socket range to filter IP and IPX packets. If
you are using non-standard port/socket ranges, you can have the parsers
recognize user-defined port/socket values. To do so, add two DWORD values,
MinUserPort and MaxUserPort, to the
\HKEY_CURRENT_USER\Software\Microsoft\DirectX\DirectPlay\Parsers registry key.
This allows you to extend the port/socket range to
[2302,2400]U{6073}U[MinUserPort,MaxUserPort].</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Because the DirectPlay and RTP
protocols are both layered on top of the UDP protocol, their parsers may
conflict. You should disable the RTP parser when analyzing DirectPlay traffic,
and vice versa.</span></p>

<h2 style='page-break-after:avoid'>Implementing a Callback Function in
DirectPlay and DirectPlay Voice</h2>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[Visual Basic]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>This topic pertains only to
applications written in C++.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>Microsoft<span style='font-size:
7.0pt'>�</span> DirectPlay<span style='font-size:7.0pt'>�</span> and DirectPlay
Voice both require you to implement and register several callback functions to
handle the events fired by DirectPlay. DirectPlay is multithreaded and will
fire multiple events concurrently. Therefore, in order to correctly and
reliably access data in DirectPlay callbacks, you are required to implement a
method of multithreading synchronization. This is known as making your callback
<i>re-entrant</i> or <i>threadsafe</i>.</p>

<h5 style='page-break-after:avoid'>Callback Function Structure</h5>

<p class=MsoNormal style='margin-bottom:6.0pt'>The structure of the callback
follows standard Microsoft Windows Win32 API programming guidelines.</p>

<p class=Ex>HRESULT WINAPI Callback(</p>

<p class=Ex>� PVOID pvUserContext,</p>

<p class=Ex>� DWORD dwMessageType,</p>

<p class=Ex>� PVOID pMessage );</p>

<p class=Ex>&nbsp;</p>

<p class=MsoNormal style='margin-bottom:6.0pt'><i>pvUserContext</i> is the a
context value you supply when you register the callback function with
DirectPlay. If you pass this value to DirectPlay when you register your
callback, the context value will be returned when DirectPlay invokes your
callback.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'><i>dwMessageType</i> is one of
the ID values passed to your callback by DirectPlay.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'><i>pMessage</i> will contain the
message passed by DirectPlay.</p>

<h5 style='page-break-after:avoid'>Registering Your Callback</h5>

<p class=MsoNormal style='margin-bottom:6.0pt'>Microsoft DirectPlay networking
callback functions are of type PFNDPNMESSAGEHANDLER. Depending on the type of
networking session, you register the address of your callback function with
IDirectPlay8Peer::Initialize, IDirectPlay8Client::Initialize, or IDirectPlay8Server::Initialize.
If you are registering a DirectPlay voice callback function, register the
address of your callback with IDirectPlayVoiceClient::Initialize or
IDirectPlayVoiceServer::Initialize, depending on the type of DirectPlay voice
session you wish to create.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>The following code snippet
demonstrates how to register a callback function with the IDirectPlay8Peer
interface.</p>

<p class=Ex>HRESULT WINAPI Callback(PVOID, DWORD, PVOID);</p>

<p class=Ex>IDirectPlay8Peer* pdp8Peer;</p>

<p class=Ex>&nbsp;</p>

<p class=Ex>// Get the server interface</p>

<p class=Ex>hr = CoCreateInstance( CLSID_DirectPlay8Peer, ...)</p>

<p class=Ex>...</p>

<p class=Ex>&nbsp;</p>

<p class=Ex>// Register the callback</p>

<p class=Ex>hr = pdp8Peer-&gt;Initialize(NULL, Callback, 0);</p>

<p class=Ex>&nbsp;</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<h2 style='page-break-after:avoid'>Implementing a DirectPlay Networking
Callback Using Critical Section Objects</h2>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>Microsoft<span style='font-size:
7.0pt'>�</span> DirectPlay<span style='font-size:7.0pt'>�</span> networking and
voice callback are multithreaded. Therefore, in order to correctly and reliably
access data in DirectPlay callbacks, you are required to implement a method of
multithreading synchronization.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Currently, there are three
methods of synchronizing mulithreaded callback data.</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Mutex Objects</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Semaphore Objects</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Critical Section Objects</span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'>The DirectPlay voice samples
that ship with the DirectX 8.0 SDK demonstrate synchronization using Critical
Section Objects, and the following topics will also demonstrate how Critical
Section Objects are used. If you wish to implement a Mutex or Semaphore Object,
these topics are discussed in the Microsoft Platform Software Development Kit
(SDK) as well as in many reference books. Implementing any of these
synchronization methods requires an expert knowledge level in these areas due
of the level of complexity and difficulty in debugging should any issues arise.</p>

<p class=Ex>CRITICAL_SECTION g_csPlayerContext;</p>

<p class=Ex>InitializeCriticalSection(&amp;g_csPlayerContext);</p>

<p class=Ex>&nbsp;</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Next, implement the DirectPlay
message callback handler. </p>

<p class=Ex>HRESULT WINAPI DirectPlayMessageHandler( PVOID pvUserContext, </p>

<p class=Ex>���������������������������������������� DWORD dwMessageId, </p>

<p class=Ex>���������������������������������������� PVOID pMsgBuffer )</p>

<p class=Ex>{</p>

<p class=Ex>��� switch( dwMessageId )</p>

<p class=Ex>��� {</p>

<p class=Ex>������� case DPN_MSGID_CREATE_PLAYER:</p>

<p class=Ex>������� {</p>

<p class=Ex>������������ EnterCriticalSection( &amp;g_csPlayerContext );</p>

<p class=Ex>������������ //callback is now locked</p>

<p class=Ex>������������ //perform operation on player data</p>

<p class=Ex>������������ LeaveCriticalSection( &amp;g_csPlayerContext );</p>

<p class=Ex>������� }</p>

<p class=Ex>��� }</p>

<p class=Ex>}</p>

<p class=Ex>&nbsp;</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Finally, during application
exit, ensure that you call the <b>DeleteCriticalSection</b> function to free
the memory associated with your critical section object.</p>

<p class=Ex>DeleteCriticalSection( &amp;g_csPlayerContext );</p>

<p class=Ex>&nbsp;</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[Visual Basic]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>Multithreaded callbacks are not
used in Visual Basic.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<h2 style='page-break-after:avoid'>Using the DirectPlay DPNSVR Application</h2>

<p class=MsoNormal style='margin-bottom:6.0pt'>Microsoft Windows does not allow
multiple processes to share a single IP or IPX port. Each application that
wants to act as a communication host must use a separate port. This restriction
creates several issues, especially when doing such tasks as enumerating running
games:</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Avoiding port conflicts. You
must choose a port that does not conflict with other applications.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Managing multiple communications
hosts on a single system. Each instance of a host must use a different port.
Client applications then have to determine which port a particular host is
using.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Avoiding ports that are already
in use. If your preferred port is in use, your application must be able to use
another port.</span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'>The DPNSVR application addresses
these issues by acting as a forwarding service for enumeration requests. When
an application begins hosting, it informs DPNSVR which port it is running on.
DPNSVR listens on a well-known port, and forwards any enumeration requests to
all Microsoft<span style='font-size:7.0pt'>�</span> DirectPlay<span
style='font-size:7.0pt'>�</span> hosts on the system. Responses to enumeration
requests contain the actual port that the host is connected to. DPNSVR offers
developers the following advantages:</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� You can write generic
enumeration routines that enumerate all the games running on a particular
system.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� You can use DirectPlay to select
the host's port. Client applications can use the services of DPNSVR to
enumerate the running games on a well-known port, and the responses will
contain the actual port that the host is connected to.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� You do not have to allow for the
situation where your application does not get the port it requests.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� You do not need to be concerned
about conflicts with other applications on the system</span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'>While most applications will
want to use the services of DPNSVR, there are some circumstances where you may
want to disable it. Two examples are:</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� You know what port you want to
use, and only one instance of your application will be running on the computer.</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� You want to restrict the ability
of players to enumerate your session. If you disable DPNSVR, only those players
that know the port that your host is connected to will be able to enumerate
your host.</span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'>For more information, see How to
Use DPNSVR.</p>

<h3 style='page-break-after:avoid'>How to Use DPNSVR</h3>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>To determine whether DPNSVR is
supported by your service provider, call the <b>GetSPCaps</b> methods supported
by the <b>IDirectPlay8Peer</b>, <b>IDirectPlay8Client</b>, or <b>IDirectPlay8Server</b>.
If the service provider supports DPNSVR, the DPNSPCAPS_SUPPORTSDPNSRV flag will
be set in the <b>dwFlags </b>member or the returned <b>DPN_SP_CAPS</b>
structure. Only IP and IPX service providers currently support DPNSVR.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Using DPNSVR requires no special
effort, because it is selected by default. If you do not want enumeration
requests forwarded to your host, you must explicitly disable DPNSVR by setting
the DPNSESSION_NODPNSVR flag in the <b>dwFlags</b> member of the <b>DPN_APPLICATION_DESC</b>
structure.</p>

<p class=Ns><span style='font-family:"Times New Roman",serif'>&nbsp;</span></p>

<p class=Nh>Note</p>

<p class=Np1>Applications can always enumerate your host if they know the port
that it is running on, even if the DPNSESSION_NODPNSVR flag is set.</p>

<p class=Ne>&nbsp;</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[Visual Basic]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>To determine whether DPNSVR is
supported by your service provider, call the <b>GetSPCaps</b> methods supported
by the <b>DirectPlay8Peer</b>, <b>DirectPlay8Client</b>, or <b>DirectPlay8Server</b>.
If the service provider supports DPNSVR, the DPNSPCAPS_SUPPORTSDPNSRV flag will
be set in the <b>dwFlags </b>member or the returned <b>DPN_SP_CAPS</b> type.
Only IP and IPX service providers currently support DPNSVR.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Using DPNSVR requires no special
effort, because it is selected by default. If you do not want enumeration
requests forwarded to your host, you must explicitly disable DPNSVR by setting
the DPNSESSION_NODPNSVR flag in the <b>dwFlags</b> member of the <b>DPN_APPLICATION_DESC</b>
type.</p>

<p class=Ns><span style='font-family:"Times New Roman",serif'>&nbsp;</span></p>

<p class=Nh>Note</p>

<p class=Np1>Applications can always enumerate your host if they know the port
that it is running on, even if the DPNSESSION_NODPNSVR flag is set.</p>

<p class=Ne>&nbsp;</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<h2 style='page-break-after:avoid'>Implementing Capture Focus</h2>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[C++]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>The concept of capturing focus
is integral to creating lobbyable game applications and lobby applications with
Microsoft<span style='font-size:7.0pt'>�</span> DirectPlay<span
style='font-size:7.0pt'>�</span> Voice support. If your game application does
not properly implement focus capture, it is possible that voice communication
will not function if your game was launched from a lobby application.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Before the DirectPlay voice
session is created, there are several initialization steps to be completed:</p>

<p class=Ex>// Create a DirectPlay voice client interface</p>

<p class=Ex>hr = CoCreateInstance( CLSID_DirectPlayVoiceClient,</p>

<p class=Ex>���������������������� NULL, </p>

<p class=Ex>���������������������� CLSCTX_INPROC_SERVER,</p>

<p class=Ex>���������������������� IID_IDirectPlayVoiceClient, </p>

<p class=Ex>���������������������� (LPVOID*) &amp;m_pVoiceClient )</p>

<p class=Ex>&nbsp;</p>

<p class=Ex>// Set the hwndAppWindow member to the window that will have</p>

<p class=Ex>// focus when your game application is running</p>

<p class=Ex>DVSOUNDDEVICECONFIG dvSoundDeviceConfig;</p>

<p class=Ex>&nbsp;</p>

<p class=Ex>dvSoundDeviceConfig.hwndAppWindow = hWnd;</p>

<p class=Ex>// Set dwFlags to DVSOUNDCONFIG_STRICTFOCUS so that only
application</p>

<p class=Ex>// windows that are in the foreground will gain focus</p>

<p class=Ex>dvSoundDeviceConfig.dwFlags = DVSOUNDCONFIG_STRICTFOCUS;</p>

<p class=Ex>&nbsp;</p>

<p class=Ex>// Connect to the voice session</p>

<p class=Ex>hr = m_pVoiceClient-&gt;Connect( &amp;dvSoundDeviceConfig, </p>

<p class=Ex>����������������������������� pdvClientConfig, </p>

<p class=Ex>����������������������������� DVFLAGS_SYNC )</p>

<p class=Ex>&nbsp;</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Once the application is
connected to the session, message will be received by your DirectPlay voice
callback. The two messages which you must handle to properly implement capture
focus are <b>DVMSGID_GAINFOCUS</b> and <b>DVMSGID_LOSTFOCUS</b>.</p>

<p class=Ex>&nbsp;</p>

<p class=Ex>HRESULT CALLBACK DirectPlayVoiceClientMessageHandler(</p>

<p class=Ex>�������������������� LPVOID lpvUserContext,</p>

<p class=Ex>�������������������� DWORD dwMessageType,</p>

<p class=Ex>�������������������� LPVOID lpMessage )</p>

<p class=Ex>{</p>

<p class=Ex>��� switch( dwMessageType )</p>

<p class=Ex>��� {</p>

<p class=Ex>���� case DVMSGID_GAINFOCUS:</p>

<p class=Ex>������� // the game application has gained focus in the system</p>

<p class=Ex>����������� break;</p>

<p class=Ex>������� case DVMSGID_LOSTFOCUS:</p>

<p class=Ex>������� // the game application has lost focus in the system</p>

<p class=Ex>����������� break;</p>

<p class=Ex>��� }</p>

<p class=Ex>� ...</p>

<p class=Ex>}</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>If recording is muted, focus
will be lost. DirectPlay voice will send a DVMSGID_LOSTFOCUS message to your
callback. When recording is unmuted, focus will be regained, with the exception
that applications using DVSOUNDCONFIG_STRICTFOCUS will only gain focus is the
application window is in the foreground.</p>

<p class=Ex>DVCLIENTCONFIG dvClientConfig;</p>

<p class=Ex>dvClientConfig.dwFlags = DVCLIENTCONFIG_RECORDMUTE;</p>

<p class=Ex>&nbsp;</p>

<p class=Ex>// Mute recording, DVMSGID_LOSTFOCUS is sent to DirectPlay</p>

<p class=Ex>// voice callback function</p>

<p class=Ex>m_pVoiceClient-&gt;SetClientConfig(dvClientConfig);</p>

<p class=Ex>&nbsp;</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:3.0pt 0in 0in 0in'>

<p class=LangBegin>[Visual Basic]</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>This topic pertains only to
applications written in C++.</p>

<div style='border:none;border-top:solid windowtext 1.0pt;padding:1.0pt 0in 0in 0in'>

<p class=LangEnd>&nbsp;</p>

</div>

<p class=MsoNormal style='margin-bottom:6.0pt'>&nbsp;</p>

<h1 style='page-break-after:avoid'>DirectPlay C++ Samples</h1>

<p class=MsoNormal style='margin-bottom:6.0pt'>The following sample
applications demonstrate the use and capabilities of the Microsoft<span
style='font-size:7.0pt'>�</span> DirectPlay<span style='font-size:7.0pt'>�</span>
application programming interface for the C++ programming language. Refer to
the Readme.txt file in each sample folder for details. All sample folders can
be found under the SDK root directory, typically C:\mssdk.</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� AddressOverride</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� ChatPeer</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� DataRelay</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� LobbyClient</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Maze</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� SimpleClientServer</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� SimplePeer</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� StagedPeer</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� VoiceClientServer</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� VoiceConnect</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� VoiceGroup</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� VoicePosition</span></p>

<p class=Leh>&nbsp;</p>

<h2 style='page-break-after:avoid'>AddressOverride</h2>

<p class=MsoNormal style='margin-bottom:6.0pt'>AddressOverride demonstrates how
to override the Microsoft<span style='font-size:7.0pt'>�</span> DirectPlay<span
style='font-size:7.0pt'>�</span> addressing in order to host or connect to
another session on the network.</p>

<p class=Term1><b>Path</b></p>

<p class=Def1>(SDK Root)\Samples\Multimedia\DirectPlay\AddressOverride </p>

<h2 style='page-break-after:avoid'>ChatPeer</h2>

<p class=MsoNormal style='margin-bottom:6.0pt'>The ChatPeer sample is similar
in form to SimplePeer. Once a player hosts or connects to a session, the
players can chat with each other by passing text strings.</p>

<p class=Term1><b>Path</b></p>

<p class=MsoNormal style='margin-bottom:6.0pt'>(SDK
Root)\Samples\Multimedia\DirectPlay\ChatPeer </p>

<h2 style='page-break-after:avoid'>DataRelay</h2>

<p class=MsoNormal style='margin-bottom:6.0pt'>The DataRelay sample is similar
to SimplePeer but differs by sending a single target (or everyone) a packet of
data with options specified in the dialog box's UI.</p>

<p class=Term1><b>Path</b></p>

<p class=MsoNormal style='margin-bottom:6.0pt'>(SDK
Root)\Samples\Multimedia\DirectPlay\DataRelay </p>

<h2 style='page-break-after:avoid'>LobbyClient</h2>

<p class=MsoNormal style='margin-bottom:6.0pt'>LobbyClient is a simple lobby
client application. It displays all registered Microsoft<span style='font-size:
7.0pt'>�</span> DirectPlay<span style='font-size:7.0pt'>�</span> applications
on the local system. It enables the user to launch one or more of these
applications using a chosen service provider. A launched lobbied application
may be told to either join or host a game.</p>

<p class=Term1><b>Path</b></p>

<p class=MsoNormal style='margin-bottom:6.0pt'>(SDK
Root)\Samples\Multimedia\DirectPlay\LobbyClient </p>

<h2 style='page-break-after:avoid'>Maze</h2>

<p class=MsoNormal style='margin-bottom:6.0pt'>The maze sample is a Microsoft<span
style='font-size:7.0pt'>�</span> DirectPlay<span style='font-size:7.0pt'>�</span>
client/server application. The client comes in two flavors: a console-based
version and a D3D client. The D3D client can optionally be run as screen saver
by copying Mazeclient.exe to your \winnt\system32\ folder and renaming it
Mazeclient.scr. Doing so will make it a screen saver that can be detected by
the display control panel application. </p>

<p class=Term1><b>Path</b></p>

<p class=MsoNormal style='margin-bottom:6.0pt'>(SDK
Root)\Samples\Multimedia\DirectPlay\Maze </p>

<h2 style='page-break-after:avoid'>SimpleClientServer</h2>

<p class=MsoNormal style='margin-bottom:6.0pt'>The SimpleClientServer sample is
a simple client/server application.</p>

<p class=Term1><b>Path</b></p>

<p class=MsoNormal style='margin-bottom:6.0pt'>(SDK
Root)\Samples\Multimedia\DirectPlay\SimpleClientServer </p>

<h2 style='page-break-after:avoid'>SimplePeer</h2>

<p class=MsoNormal style='margin-bottom:6.0pt'>The SimplePeer sample
illustrates how to implement a simple peer-to-peer application. After joining
or creating a session, the game begins immediately. Other players may join the
session in progress at any time. </p>

<p class=Term1><b>Path</b></p>

<p class=MsoNormal style='margin-bottom:6.0pt'>(SDK
Root)\Samples\Multimedia\DirectPlay\SimplePeer</p>

<h2 style='page-break-after:avoid'>StagedPeer</h2>

<p class=MsoNormal style='margin-bottom:6.0pt'>The StagedPeer sample connects
players together with two dialog boxes that prompt users on the connection
settings needed to join or create a session. After the user connects to a
session, the sample displays a multiplayer stage that enables all players connected
to the same session to chat. Players can start a new game when everyone is
ready and the host decides to begin. The host may reject players or close
player slots.</p>

<p class=Term1><b>Path</b></p>

<p class=MsoNormal style='margin-bottom:6.0pt'>(SDK
Root)\Samples\Multimedia\DirectPlay\StagedPeer </p>

<h2 style='page-break-after:avoid'>VoiceClientServer</h2>

<p class=MsoNormal style='margin-bottom:6.0pt'>The VoiceClientServer sample is
a simple Microsoft<span style='font-size:7.0pt'>�</span> DirectPlay<span
style='font-size:7.0pt'>�</span> voice-based client/server application.</p>

<p class=Term1><b>Path</b></p>

<p class=MsoNormal style='margin-bottom:6.0pt'>(SDK
Root)\Samples\Multimedia\DirectPlay\VoiceClientServer</p>

<h2 style='page-break-after:avoid'>VoiceConnect</h2>

<p class=MsoNormal style='margin-bottom:6.0pt'>The VoiceConnect sample shows
how to network other players to start a Microsoft<span style='font-size:7.0pt'>�</span>
DirectPlay<span style='font-size:7.0pt'>�</span> Voice chat session. After
joining or creating a session, the players may use a microphone to talk to one
other. Other players may join the session in progress at any time.</p>

<p class=Term1><b>Path</b></p>

<p class=MsoNormal style='margin-bottom:6.0pt'>(SDK
Root)\Samples\Multimedia\DirectPlay\VoiceConnect </p>

<h2 style='page-break-after:avoid'>VoiceGroup</h2>

<p class=MsoNormal style='margin-bottom:6.0pt'>The VoiceGroup sample shows how
use Microsoft<span style='font-size:7.0pt'>�</span> DirectPlay<span
style='font-size:7.0pt'>�</span> voice to enable users to talk to a specific
group of players.</p>

<p class=Term1><b>Path</b></p>

<p class=MsoNormal style='margin-bottom:6.0pt'>(SDK
Root)\Samples\Multimedia\DirectPlay\VoiceGroup </p>

<h2 style='page-break-after:avoid'>VoicePosition</h2>

<p class=MsoNormal style='margin-bottom:6.0pt'>The VoicePosition sample shows
how use Microsoft<span style='font-size:7.0pt'>�</span> DirectPlay<span
style='font-size:7.0pt'>�</span> Voice with 3-D positioning. The sample uses a
simple 2-D grid to represent a playing field. Players can move around the
playing field to hear the effects of 3-D spatialization.</p>

<p class=Term1><b>Path</b></p>

<p class=MsoNormal style='margin-bottom:6.0pt'>(SDK
Root)\Samples\Multimedia\DirectPlay\VoicePosition </p>

<p class=MsoNormal style='margin-bottom:6.0pt'>&nbsp;</p>

<h1 style='page-break-after:avoid'>DirectPlay Visual Basic Samples</h1>

<p class=MsoNormal style='margin-bottom:6.0pt'>The following sample
applications demonstrate the use and capabilities of the Microsoft<span
style='font-size:7.0pt'>�</span> DirectPlay<span style='font-size:7.0pt'>�</span>
application programming interface for the Visual Basic programming language.
Refer to the Readme.txt file in each sample folder for details. All sample
folders can be found under the SDK root directory, typically C:\mssdk.</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Chat</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Conferencer</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� DataRelay</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� DXVB Messenger</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Memory</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� SimpleClient</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� SimplePeer</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� SimpleServer</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� SimpleVoice</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� StagedPeer</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� VoiceGroup</span></p>

<p class=Leh>&nbsp;</p>

<h2 style='page-break-after:avoid'>Chat</h2>

<p class=MsoNormal style='margin-bottom:6.0pt'>The Chat sample is similar in
form to SimplePeer. Once a player hosts or connects to a session, the players
can chat with either other by passing text strings.</p>

<p class=Term1><b>Path</b></p>

<p class=MsoNormal style='margin-bottom:6.0pt'>(SDK Root)\Samples\Multimedia\VBSamples\DirectPlay\Chat</p>

<h2 style='page-break-after:avoid'>Conferencer</h2>

<p class=MsoNormal style='margin-bottom:6.0pt'>The Conferencer sample is
similar in form to Microsoft NetMeeting.</p>

<p class=Term1><b>Path</b></p>

<p class=MsoNormal style='margin-bottom:6.0pt'>(SDK
Root)\Samples\Multimedia\VBSamples\DirectPlay\Conferencer</p>

<h2 style='page-break-after:avoid'>DataRelay</h2>

<p class=MsoNormal style='margin-bottom:6.0pt'>The DataRelay sample is similar
to SimplePeer but differs by sending a packet of data to a single target (or
everyone) with options specified in the dialog box's UI. </p>

<p class=Term1><b>Path</b></p>

<p class=MsoNormal style='margin-bottom:6.0pt'>(SDK
Root)\Samples\Multimedia\VBSamples\DirectPlay\DataRelay </p>

<h2 style='page-break-after:avoid'>DXVB Messenger</h2>

<p class=MsoNormal style='margin-bottom:6.0pt'>The DXVBMessenger sample is a
simple client/server instant messaging application.</p>

<p class=Term1><b>Path</b></p>

<p class=MsoNormal style='margin-bottom:6.0pt'>(SDK
Root)\Samples\Multimedia\VBSamples\DirectPlay\DXVBMessenger</p>

<h2 style='page-break-after:avoid'>Memory</h2>

<p class=MsoNormal style='margin-bottom:6.0pt'>Memory is a simple game in which
you match 'tiles' and try to score the most points.</p>

<p class=Term1><b>Path</b></p>

<p class=MsoNormal style='margin-bottom:6.0pt'>(SDK
Root)\Samples\Multimedia\VBSamples\DirectPlay\Memory</p>

<h2 style='page-break-after:avoid'>SimpleClient</h2>

<p class=MsoNormal style='margin-bottom:6.0pt'>The SimpleClient sample is a
simple application that can connect to a server, and make funny faces to other
players on that server.</p>

<p class=Term1><b>Path</b></p>

<p class=MsoNormal style='margin-bottom:6.0pt'>(SDK
Root)\Samples\Multimedia\VBSamples\DirectPlay\SimpleClient</p>

<h2 style='page-break-after:avoid'>SimplePeer</h2>

<p class=MsoNormal style='margin-bottom:6.0pt'>The SimplePeer sample allows
players to make funny faces. Players can either be peers, or the session host.</p>

<p class=Term1><b>Path</b></p>

<p class=MsoNormal style='margin-bottom:6.0pt'>(SDK
Root)\Samples\Multimedia\VBSamples\DirectPlay\SimplePeer</p>

<h2 style='page-break-after:avoid'>SimpleServer</h2>

<p class=MsoNormal style='margin-bottom:6.0pt'>The SimpleServer sample is a
simple Server application that can connect and route client messages.</p>

<p class=Term1><b>Path</b></p>

<p class=MsoNormal style='margin-bottom:6.0pt'>(SDK
Root)\Samples\Multimedia\VBSamples\DirectPlay\SimpleServer</p>

<h2 style='page-break-after:avoid'>SimpleVoice</h2>

<p class=MsoNormal style='margin-bottom:6.0pt'>The SimpleVoice sample is
similar in form to SimplePeer. Once a player hosts or connects to a session,
the players can chat with either other.</p>

<p class=Term1><b>Path</b></p>

<p class=MsoNormal style='margin-bottom:6.0pt'>(SDK
Root)\Samples\Multimedia\VBSamples\DirectPlay\SimpleVoice</p>

<h2 style='page-break-after:avoid'>StagedPeer</h2>

<p class=MsoNormal style='margin-bottom:6.0pt'>The StagedPeer sample connects
players together with two dialog boxes that prompt users on the connection
settings needed to join or create a session. After the user connects to a
session, the sample displays a multiplayer stage that allows all players connected
to the same session to chat. Players can start a new game when everyone is
ready and the host decides to begin. The host may reject players or close
player slots.</p>

<p class=Term1><b>Path</b></p>

<p class=MsoNormal style='margin-bottom:6.0pt'>(SDK
Root)\Samples\Multimedia\VBSamples\DirectPlay\StagedPeer</p>

<h2 style='page-break-after:avoid'>VoiceGroup</h2>

<p class=MsoNormal style='margin-bottom:6.0pt'>The VoiceGroup sample is similar
in form to SimpleVoice. Once a player hosts or connects to a session, the
players can chat with either other.</p>

<p class=Term1><b>Path</b></p>

<p class=MsoNormal style='margin-bottom:6.0pt'>(SDK
Root)\Samples\Multimedia\VBSamples\DirectPlay\VoiceGroup</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>y</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>&nbsp;</p>

<h1 style='page-break-after:avoid'>DirectPlay C/C++ Reference</h1>

<p class=MsoNormal style='margin-bottom:6.0pt'>Reference material for the
Microsoft<span style='font-size:7.0pt'>�</span> DirectPlay<span
style='font-size:7.0pt'>�</span> C/C++ application programming interface is
divided into the following categories.</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Interfaces</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Functions</span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Callback Functions </span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� System Messages </span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Structures </span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� Return Values </span></p>

<p class=Leh>&nbsp;</p>

<h2 style='page-break-after:avoid'>Interfaces</h2>

<p class=MsoNormal style='margin-bottom:6.0pt'>This section contains references
for methods of the following Microsoft<span style='font-size:7.0pt'>�</span>
DirectPlay<span style='font-size:7.0pt'>�</span> interfaces.</p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� <b>IDirectPlay8Peer</b></span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� <b>IDirectPlay8Client</b></span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� <b>IDirectPlay8Server</b></span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� <b>IDirectPlayVoiceClient</b></span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� <b>IDirectPlayVoiceServer</b></span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� <b>IDirectPlayVoiceTest</b></span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� <b>IDirectPlay8LobbyClient</b></span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� <b>IDirectPlay8LobbiedApplication</b></span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� <b>IDirectPlay8Address</b></span></p>

<p class=Lb1><span
style='font-family:"Times New Roman",serif'>�� <b>IDirectPlay8AddressIP</b></span></p>

<p class=Leh>&nbsp;</p>

<p class=Rh1 style='page-break-after:avoid'>IDirectPlay8Peer</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Applications use the methods of
the <b>IDirectPlay8Peer</b> interface to create a peer-to-peer Microsoft<span
style='font-size:7.0pt'>�</span> DirectPlay<span style='font-size:7.0pt'>�</span>
session.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>The methods of the <b>IDirectPlay8Peer</b>
interface can be organized into the following groups.</p>

<table class=MsoNormalTable border=0 cellspacing=0 cellpadding=0
 style='border-collapse:collapse'>
 <tr>
  <td width=160 valign=top style='width:120.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf><b>Session Management</b></p>
  </td>
  <td width=304 valign=top style='width:227.95pt;padding:0in 0in 0in 0in'>
  <p class=Tp><b>Close</b></p>
  </td>
 </tr>
 <tr>
  <td width=160 valign=top style='width:120.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>&nbsp;</p>
  </td>
  <td width=304 valign=top style='width:227.95pt;padding:0in 0in 0in 0in'>
  <p class=Tp><b>Connect</b></p>
  </td>
 </tr>
 <tr>
  <td width=160 valign=top style='width:120.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>&nbsp;</p>
  </td>
  <td width=304 valign=top style='width:227.95pt;padding:0in 0in 0in 0in'>
  <p class=Tp><b>EnumHosts</b></p>
  </td>
 </tr>
 <tr>
  <td width=160 valign=top style='width:120.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>&nbsp;</p>
  </td>
  <td width=304 valign=top style='width:227.95pt;padding:0in 0in 0in 0in'>
  <p class=Tp><b>EnumServiceProviders</b></p>
  </td>
 </tr>
 <tr>
  <td width=160 valign=top style='width:120.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>&nbsp;</p>
  </td>
  <td width=304 valign=top style='width:227.95pt;padding:0in 0in 0in 0in'>
  <p class=Tp><b>GetApplicationDesc</b></p>
  </td>
 </tr>
 <tr>
  <td width=160 valign=top style='width:120.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>&nbsp;</p>
  </td>
  <td width=304 valign=top style='width:227.95pt;padding:0in 0in 0in 0in'>
  <p class=Tp><b>GetCaps</b></p>
  </td>
 </tr>
 <tr>
  <td width=160 valign=top style='width:120.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>&nbsp;</p>
  </td>
  <td width=304 valign=top style='width:227.95pt;padding:0in 0in 0in 0in'>
  <p class=Tp><b>GetConnectionInfo</b></p>
  </td>
 </tr>
 <tr>
  <td width=160 valign=top style='width:120.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>&nbsp;</p>
  </td>
  <td width=304 valign=top style='width:227.95pt;padding:0in 0in 0in 0in'>
  <p class=Tp><b>GetSPCaps</b></p>
  </td>
 </tr>
 <tr>
  <td width=160 valign=top style='width:120.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>&nbsp;</p>
  </td>
  <td width=304 valign=top style='width:227.95pt;padding:0in 0in 0in 0in'>
  <p class=Tp><b>Host</b></p>
  </td>
 </tr>
 <tr>
  <td width=160 valign=top style='width:120.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>&nbsp;</p>
  </td>
  <td width=304 valign=top style='width:227.95pt;padding:0in 0in 0in 0in'>
  <p class=Tp><b>SetApplicationDesc</b></p>
  </td>
 </tr>
 <tr>
  <td width=160 valign=top style='width:120.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>&nbsp;</p>
  </td>
  <td width=304 valign=top style='width:227.95pt;padding:0in 0in 0in 0in'>
  <p class=Tp><b>SetCaps</b></p>
  </td>
 </tr>
 <tr>
  <td width=160 valign=top style='width:120.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf><b>&nbsp;</b></p>
  </td>
  <td width=304 valign=top style='width:227.95pt;padding:0in 0in 0in 0in'>
  <p class=Tp><b>SetSPCaps</b></p>
  </td>
 </tr>
 <tr>
  <td width=160 valign=top style='width:120.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>&nbsp;</p>
  </td>
  <td width=304 valign=top style='width:227.95pt;padding:0in 0in 0in 0in'>
  <p class=Tp><b>TerminateSession</b></p>
  </td>
 </tr>
 <tr>
  <td width=160 valign=top style='width:120.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf><b>Message Management</b></p>
  </td>
  <td width=304 valign=top style='width:227.95pt;padding:0in 0in 0in 0in'>
  <p class=Tp><b>GetSendQueueInfo</b></p>
  </td>
 </tr>
 <tr>
  <td width=160 valign=top style='width:120.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>&nbsp;</p>
  </td>
  <td width=304 valign=top style='width:227.95pt;padding:0in 0in 0in 0in'>
  <p class=Tp><b>Initialize</b></p>
  </td>
 </tr>
 <tr>
  <td width=160 valign=top style='width:120.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>&nbsp;</p>
  </td>
  <td width=304 valign=top style='width:227.95pt;padding:0in 0in 0in 0in'>
  <p class=Tp><b>ReturnBuffer</b></p>
  </td>
 </tr>
 <tr>
  <td width=160 valign=top style='width:120.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>&nbsp;</p>
  </td>
  <td width=304 valign=top style='width:227.95pt;padding:0in 0in 0in 0in'>
  <p class=Tp><b>SendTo</b></p>
  </td>
 </tr>
 <tr>
  <td width=160 valign=top style='width:120.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf><b>Player Management</b></p>
  </td>
  <td width=304 valign=top style='width:227.95pt;padding:0in 0in 0in 0in'>
  <p class=Tp><b>DestroyPeer</b></p>
  </td>
 </tr>
 <tr>
  <td width=160 valign=top style='width:120.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>&nbsp;</p>
  </td>
  <td width=304 valign=top style='width:227.95pt;padding:0in 0in 0in 0in'>
  <p class=Tp><b>GetPeerInfo</b></p>
  </td>
 </tr>
 <tr>
  <td width=160 valign=top style='width:120.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>&nbsp;</p>
  </td>
  <td width=304 valign=top style='width:227.95pt;padding:0in 0in 0in 0in'>
  <p class=Tp><b>SetPeerInfo</b></p>
  </td>
 </tr>
 <tr>
  <td width=160 valign=top style='width:120.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>&nbsp;</p>
  </td>
  <td width=304 valign=top style='width:227.95pt;padding:0in 0in 0in 0in'>
  <p class=Tp><b>GetPlayerContext</b></p>
  </td>
 </tr>
 <tr>
  <td width=160 valign=top style='width:120.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf><b>Group Management</b></p>
  </td>
  <td width=304 valign=top style='width:227.95pt;padding:0in 0in 0in 0in'>
  <p class=Tp><b>AddPlayerToGroup</b></p>
  </td>
 </tr>
 <tr>
  <td width=160 valign=top style='width:120.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>&nbsp;</p>
  </td>
  <td width=304 valign=top style='width:227.95pt;padding:0in 0in 0in 0in'>
  <p class=Tp><b>CreateGroup</b></p>
  </td>
 </tr>
 <tr>
  <td width=160 valign=top style='width:120.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>&nbsp;</p>
  </td>
  <td width=304 valign=top style='width:227.95pt;padding:0in 0in 0in 0in'>
  <p class=Tp><b>DestroyGroup</b></p>
  </td>
 </tr>
 <tr>
  <td width=160 valign=top style='width:120.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>&nbsp;</p>
  </td>
  <td width=304 valign=top style='width:227.95pt;padding:0in 0in 0in 0in'>
  <p class=Tp><b>EnumPlayersAndGroups</b></p>
  </td>
 </tr>
 <tr>
  <td width=160 valign=top style='width:120.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>&nbsp;</p>
  </td>
  <td width=304 valign=top style='width:227.95pt;padding:0in 0in 0in 0in'>
  <p class=Tp><b>EnumGroupMembers</b></p>
  </td>
 </tr>
 <tr>
  <td width=160 valign=top style='width:120.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>&nbsp;</p>
  </td>
  <td width=304 valign=top style='width:227.95pt;padding:0in 0in 0in 0in'>
  <p class=Tp><b>GetGroupContext</b></p>
  </td>
 </tr>
 <tr>
  <td width=160 valign=top style='width:120.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>&nbsp;</p>
  </td>
  <td width=304 valign=top style='width:227.95pt;padding:0in 0in 0in 0in'>
  <p class=Tp><b>GetGroupInfo</b></p>
  </td>
 </tr>
 <tr>
  <td width=160 valign=top style='width:120.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>&nbsp;</p>
  </td>
  <td width=304 valign=top style='width:227.95pt;padding:0in 0in 0in 0in'>
  <p class=Tp><b>RemovePlayerFromGroup</b></p>
  </td>
 </tr>
 <tr>
  <td width=160 valign=top style='width:120.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>&nbsp;</p>
  </td>
  <td width=304 valign=top style='width:227.95pt;padding:0in 0in 0in 0in'>
  <p class=Tp><b>SetGroupInfo</b></p>
  </td>
 </tr>
 <tr>
  <td width=160 valign=top style='width:120.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf><b>Miscellaneous</b></p>
  </td>
  <td width=304 valign=top style='width:227.95pt;padding:0in 0in 0in 0in'>
  <p class=Tp><b>CancelAsyncOperation</b></p>
  </td>
 </tr>
 <tr>
  <td width=160 valign=top style='width:120.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>&nbsp;</p>
  </td>
  <td width=304 valign=top style='width:227.95pt;padding:0in 0in 0in 0in'>
  <p class=Tp><b>GetLocalHostAddresses</b></p>
  </td>
 </tr>
 <tr>
  <td width=160 valign=top style='width:120.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>&nbsp;</p>
  </td>
  <td width=304 valign=top style='width:227.95pt;padding:0in 0in 0in 0in'>
  <p class=Tp><b>GetPeerAddress</b></p>
  </td>
 </tr>
 <tr>
  <td width=160 valign=top style='width:120.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>&nbsp;</p>
  </td>
  <td width=304 valign=top style='width:227.95pt;padding:0in 0in 0in 0in'>
  <p class=Tp><b>RegisterLobby</b></p>
  </td>
 </tr>
</table>

<p class=Tes>&nbsp;</p>

<p class=Rmh style='page-break-after:avoid;background:#FFFFBA'><span
style='color:black'>Requirements </span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'><b>&nbsp;&nbsp;Windows NT/2000: </b>Available
as a redistributable for Windows 2000 and later.<br>
<b>&nbsp;&nbsp;Windows 95/98: </b>Available as a redistributable for Windows 95
and later.<br>
<b>&nbsp;&nbsp;Header: </b>Declared in Dplay8.h.</p>

<p class=Rh2 style='page-break-after:avoid'>IDirectPlay8Peer::AddPlayerToGroup</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Adds a peer to a group. </p>

<p class=MsoNormal style='margin-bottom:6.0pt'>When this method is called, all
peers connected to the application receive a <b>DPN_MSGID_ADD_PLAYER_TO_GROUP</b>
message.</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>HRESULT AddPlayerToGroup(</b></p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>const DPNID</b> <i>idGroup</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>const DPNID</b> <i>idClient</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>PVOID const</b> <i>pvAsyncContext</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>DPNHANDLE *const</b> <i>phAsyncHandle</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>const DWORD</b> <i>dwFlags</i></p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>);</b></p>

<p class=Rmh style='page-break-after:avoid'>Parameters</p>

<p class=Term1><i>idGroup</i></p>

<p class=Def1>Variable of type <b>DPNID</b> that specifies the identifier of
the group to add the peer to.</p>

<p class=Term1><i>idClient</i></p>

<p class=Def1>Variable of type <b>DPNID</b> that specifies the identifier of
the peer that is added to the group.</p>

<p class=Term1><i>pvAsyncContext</i></p>

<p class=Def1>Pointer to the user-supplied context, which is returned in the <b>pvUserContext</b>
member of the <b>DPN_MSGID_ASYNC_OP_COMPLETE</b> system message. This parameter
is optional and may be set to NULL.</p>

<p class=Term1><i>phAsyncHandle</i></p>

<p class=Def1>A <b>DPNHANDLE</b>. A value will be returned. However, Microsoft<span
style='font-size:7.0pt'>�</span> DirectPlay<span style='font-size:7.0pt'>�</span>
8.0 does not permit cancellation of this operation, so the value cannot be
used.</p>

<p class=Term1><i>dwFlags</i></p>

<p class=Def1>Flag that controls how this method is processed. The following
flag can be set for this method.</p>

<p class=Term2>DPNADDPLAYERTOGROUP_SYNC</p>

<p class=Def2>Causes the method to process synchronously.</p>

<p class=Rmh style='page-break-after:avoid'>Return Values</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Returns S_OK if this method is
processed synchronously and is successful. By default, this method runs
asynchronously and usually returns DPNSUCCESS_PENDING. It may also return one
of the following error values.</p>

<table class=MsoNormalTable border=0 cellspacing=0 cellpadding=0
 style='border-collapse:collapse'>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_INVALIDFLAGS</p>
  </td>
 </tr>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_INVALIDGROUP</p>
  </td>
 </tr>
</table>

<p class=Tes>&nbsp;</p>

<p class=Rmh style='page-break-after:avoid'>Remarks</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Any peer can add itself or
another peer to an existing group. Once the peer is successfully added to the
group, all messages sent to the group are also sent to the peer.</p>

<p class=Rmh style='page-break-after:avoid;background:#FFFFBA'><span
style='color:black'>Requirements </span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'><b>&nbsp;&nbsp;Windows NT/2000: </b>Available
as a redistributable for Windows 2000 and later.<br>
<b>&nbsp;&nbsp;Windows 95/98: </b>Available as a redistributable for Windows 95
and later.<br>
<b>&nbsp;&nbsp;Header: </b>Declared in Dplay8.h.</p>

<p class=Rh2 style='page-break-after:avoid'>IDirectPlay8Peer::CancelAsyncOperation</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Cancels asynchronous requests.
For instance, several methods of the <b>IDirectPlay8Peer</b> interface run
asynchronously by default. Depending on the situation, you might want to cancel
requests before they are processed. All the methods of this interface that can
run asynchronously return an <i>hAsyncHandle</i> parameter.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Specific requests are canceled
by passing the <i>hAsyncHandle</i> of the request in this method�s <i>hAsyncHandle
</i>parameter. You can cancel all pending asynchronous operations by calling
this method, specifying NULL in the <i>hAsyncHandle </i>parameter, and
specifying DPNCANCEL_ALL_OPERATIONS in the <i>dwFlags </i>parameter. If a
specific handle is provided to this method, no flags should be set.</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>HRESULT CancelAsyncOperation(</b></p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>const DPNHANDLE</b> <i>hAsyncHandle</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>const DWORD</b> <i>dwFlags</i></p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>);</b></p>

<p class=Rmh style='page-break-after:avoid'>Parameters</p>

<p class=Term1><i>hAsyncHandle</i></p>

<p class=Def1>Handle of the asynchronous operation to stop. You receive this
handle when you call one of several methods that support asynchronous
operations. This value can be set to NULL to stop all operations or a
particular type of asynchronous request. If you specify a particular handle for
the request, the <i>dwFlags</i> parameter must be 0.</p>

<p class=Term1><i>dwFlags</i></p>

<p class=Def1>Flag that specifies which asynchronous request is to be canceled.
One of the following flags can be set. </p>

<p class=Term2>DPNCANCEL_ENUM</p>

<p class=Def2>Cancel all asynchronous <b>IDirectPlay8Peer::EnumHosts</b>
requests. A single <b>EnumHosts</b> request can be canceled by specifying the
handle returned from the <b>EnumHosts</b> method.</p>

<p class=Term2>DPNCANCEL_CONNECT</p>

<p class=Def2>Cancel an asynchronous <b>IDirectPlay8Peer::Connect</b> request.</p>

<p class=Term2>DPNCANCEL_SEND</p>

<p class=Def2>Cancel an asynchronous <b>IDirectPlay8Peer::SendTo</b> request.</p>

<p class=Term2>DPNCANCEL_ALL_OPERATIONS</p>

<p class=Def2>Cancel all asynchronous <b>Connect, Send, and SentTo </b>operations.</p>

<p class=Rmh style='page-break-after:avoid'>Return Values</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Returns S_OK if successful, or
one of the following error values. </p>

<table class=MsoNormalTable border=0 cellspacing=0 cellpadding=0
 style='border-collapse:collapse'>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_CANNOTCANCEL</p>
  </td>
 </tr>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_INVALIDFLAGS</p>
  </td>
 </tr>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_INVALIDHANDLE</p>
  </td>
 </tr>
</table>

<p class=Tes>&nbsp;</p>

<p class=Rmh style='page-break-after:avoid'>Remarks</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>You can use this method to
cancel an asynchronous operation for the <b>IDirectPlay8Peer::Connect</b>, <b>IDirectPlay8Peer::SendTo</b>,
and <b>IDirectPlay8Peer::EnumHosts</b> methods. Microsoft<span
style='font-size:7.0pt'>�</span> DirectPlay<span style='font-size:7.0pt'>�</span>
8.0 does not support cancellation of other asynchronous operations.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>You can cancel a send request by
providing the handle returned from the <b>IDirectPlay8Peer::SendTo</b> method.
A <b>DPN_MSGID_SEND_COMPLETE</b>, or <b>DPN_CONNECT_COMPLETE </b>system message
is still posted to the application�s message handler for each asynchronous send
request that is sent without the DPNSEND_NOCOMPLETE flag set. Send requests
that are canceled by this method return DPNERR_USERCANCEL in the <b>hResultCode</b>
member of the <b>DPN_MSGID_SEND_COMPLETE</b> message.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>If you set the
DPNCANCEL_ALL_OPERATIONS, DPN_CANCELCONNECT, DPN_CANCELSEND, or DPNCANCEL_ENUM
flags in <i>dwFlags</i>, DirectPlay will attempt to cancel all matching
operations. This method will return an error if any attempted cancellation
fails, even though some cancellations may have been successful.</p>

<p class=Ns><span style='font-family:"Times New Roman",serif'>&nbsp;</span></p>

<p class=Nh>Note</p>

<p class=Np1>The completion message might not arrive until after this method
returns. Do not assume that the operation has been terminated until you have
received a <b>DPN_MSGID_SEND_COMPLETE</b>, <b>DPN_MSGID_CONNECT_COMPLETE</b>,
or <b>DPN_MSGID_ASYNC_OP_COMPLETE</b> message.</p>

<p class=Ne>&nbsp;</p>

<p class=Rmh style='page-break-after:avoid;background:#FFFFBA'><span
style='color:black'>Requirements </span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'><b>&nbsp;&nbsp;Windows NT/2000: </b>Available
as a redistributable for Windows 2000 and later.<br>
<b>&nbsp;&nbsp;Windows 95/98: </b>Available as a redistributable for Windows 95
and later.<br>
<b>&nbsp;&nbsp;Header: </b>Declared in Dplay8.h.</p>

<p class=Rh2 style='page-break-after:avoid'>IDirectPlay8Peer::Close</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Closes the open connection with
a session. This method must be called on any object successfully initialized
with <b>IDirectPlay8Peer::Initialize</b>.</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>HRESULT Close(</b></p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>const DWORD </b><i>dwFlags</i></p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>);</b></p>

<p class=Rmh style='page-break-after:avoid'>Parameters</p>

<p class=Term1><i>dwFlags</i></p>

<p class=Def1>Reserved. Must be 0.</p>

<p class=Rmh style='page-break-after:avoid'>Return Values</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Returns S_OK if successful, or
the following error value. </p>

<table class=MsoNormalTable border=0 cellspacing=0 cellpadding=0
 style='border-collapse:collapse'>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_UNINITIALIZED</p>
  </td>
 </tr>
</table>

<p class=Tes>&nbsp;</p>

<p class=Rmh style='page-break-after:avoid'>Remarks</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>This method will cancel any
operations still outstanding. It will block until all callback indications on
other threads have returned.</p>

<p class=Rmh style='page-break-after:avoid;background:#FFFFBA'><span
style='color:black'>Requirements </span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'><b>&nbsp;&nbsp;Windows NT/2000: </b>Available
as a redistributable for Windows 2000 and later.<br>
<b>&nbsp;&nbsp;Windows 95/98: </b>Available as a redistributable for Windows 95
and later.<br>
<b>&nbsp;&nbsp;Header: </b>Declared in Dplay8.h.</p>

<p class=Rh2 style='page-break-after:avoid'>IDirectPlay8Peer::Connect</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Establishes the connection to
all the peers in a peer-to-peer session. Once a connection is established, the
communication channel on the interface is open and the application should
expect messages to arrive immediately. No messages can be sent by way of the <b>IDirectPlay8Peer::SendTo</b>
method until the connection has completed.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Before this method is called,
you can obtain application descriptions and the addresses of the associated
hosts by calling <b>IDirectPlay8Peer::EnumHosts</b>. The <b>EnumHosts</b>
method returns a <b>DPN_APPLICATION_DESC</b> structure for each currently
hosted application. The structure describes the application, including the
instance GUID of the application.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>If this method is called
asynchronously (which is the default choice) and returns DPNSUCCESS_PENDING,
when the connection completes a <b>DPN_MSGID_CONNECT_COMPLETE</b> message is
sent to the application�s message handler.</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>HRESULT Connect(</b></p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>const DPN_APPLICATION_DESC *const</b>
<i>pdnAppDesc</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>IDirectPlay8Address *const</b> <i>pHostAddr</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>IDirectPlay8Address *const</b> <i>pDeviceInfo</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>const DPN_SECURITY_DESC *const</b> <i>pdnSecurity</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>const DPN_SECURITY_CREDENTIALS
*const</b> <i>pdnCredentials</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>const void *const</b> <i>pvUserConnectData</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>const DWORD</b> <i>dwUserConnectDataSize</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>void *const</b> <i>pvPlayerContext</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>void *const</b> <i>pvAsyncContext</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>DPNHANDLE *const</b> <i>phAsyncHandle</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>const DWORD</b> <i>dwFlags</i></p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>);</b></p>

<p class=Rmh style='page-break-after:avoid'>Parameters</p>

<p class=Term1><i>pdnAppDesc</i></p>

<p class=Def1>Pointer to a <b>DPN_APPLICATION_DESC</b> structure that describes
the application. Only some of the members of this structure are used by this
method. The only members that you must set are <b>dwSize </b>and <b>guidApplication</b>.
You can also set <b>guidInstance</b>,<b> pwszPassword</b>,<b> </b>and <b>dwFlags</b>.</p>

<p class=Term1><i>pHostAddr</i></p>

<p class=Def1>Pointer to an <b>IDirectPlay8Address</b> interface that specifies
the addressing information to use to connect to the computer that is hosting.</p>

<p class=Term1><i>pDeviceInfo</i></p>

<p class=Def1>Pointer to an <b>IDirectPlay8Address</b> interface that specifies
the network adapter (for example, NIC, modem, and so on) to use to connect to
the server.</p>

<p class=Term1><i>pdnSecurity</i></p>

<p class=Def1>Reserved. Must be NULL.</p>

<p class=Term1><i>pdnCredentials</i></p>

<p class=Def1>Reserved. Must be NULL.</p>

<p class=Term1><i>pvUserConnectData</i></p>

<p class=Def1>Pointer to application-specific data provided to the host or
server to further validate the connection. This data is sent to the <b>DPN_MSGID_INDICATE_CONNECT</b>
message in the <b>pvUserConnectData</b> member. This parameter is optional and
may be set to NULL if no additional connection validation is provided by the
user code.</p>

<p class=Term1><i>dwUserConnectDataSize</i></p>

<p class=Def1>Variable of type <b>DWORD</b> that specifies the size of the data
contained in the <i>pvUserConnectData</i> parameter.</p>

<p class=Term1><i>pvPlayerContext</i></p>

<p class=Def1>Pointer to the context value of the local player. This value is
preset when the local computer handles the <b>DPN_MSGID_CREATE_PLAYER</b>
message. This parameter is optional and may be set to NULL.</p>

<p class=Term1><i>pvAsyncContext</i></p>

<p class=Def1>Pointer to the user-supplied context, which is returned in the <b>pvUserContext</b>
member of the <b>DPN_MSGID_CONNECT_COMPLETE</b> system message. This parameter
is optional and may be set to NULL.</p>

<p class=Term1><i>phAsyncHandle</i></p>

<p class=Def1>A <b>DPNHANDLE</b>.<b> </b>When the method returns, <i>phAsyncHandle</i>
will point to a handle that you can pass to <b>IDirectPlay8Peer::CancelAsyncOperation</b>
to cancel the operation. This parameter must be set to NULL if you set the
DPNCONNECT_SYNC flag in <i>dwFlags. </i></p>

<p class=Term1><i>dwFlags</i></p>

<p class=Def1>Flag that describes the connection mode. You can set the
following flags.</p>

<p class=Term2>DPNCONNECT_OKTOQUERYFORADDRESSING</p>

<p class=Def2>Setting this flag will display a standard Microsoft<span
style='font-size:7.0pt'>�</span> DirectPlay<span style='font-size:7.0pt'>�</span>
dialog box, which queries the user for more information if not enough
information is passed in this method.</p>

<p class=Term2>DPNCONNECT_SYNC</p>

<p class=Def2>Process the connection request synchronously. Your message
handler still receives a DPN_MSGID_CONNECT_COMPLETE message, so that you can
process any connection reply data from the host. You will receive this message
before <b>IDirectPlay8Peer::Connect</b> returns.</p>

<p class=Rmh style='page-break-after:avoid'>Return Values</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Returns S_OK if this method is
processed synchronously and is successful. By default, this method runs
asynchronously and normally returns DPNSUCCESS_PENDING. It may also return one
of the following error values.</p>

<table class=MsoNormalTable border=0 cellspacing=0 cellpadding=0
 style='border-collapse:collapse'>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_HOSTREJECTEDCONNECTION</p>
  </td>
 </tr>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_INVALIDAPPLICATION</p>
  </td>
 </tr>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_INVALIDDEVICEADDRESS</p>
  </td>
 </tr>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_INVALIDFLAGS</p>
  </td>
 </tr>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_INVALIDHOSTADDRESS</p>
  </td>
 </tr>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_INVALIDINSTANCE</p>
  </td>
 </tr>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_INVALIDINTERFACE</p>
  </td>
 </tr>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_INVALIDPASSWORD</p>
  </td>
 </tr>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_NOCONNECTION</p>
  </td>
 </tr>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_NOTHOST</p>
  </td>
 </tr>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_SESSIONFULL</p>
  </td>
 </tr>
</table>

<p class=Tes>&nbsp;</p>

<p class=Rmh style='page-break-after:avoid'>Remarks</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Although multiple enumerations
can be run concurrently and can be run across the duration of a connection,
only one connection is allowed per interface. To establish a connection to more
than one application, you must create another interface. </p>

<p class=MsoNormal style='margin-bottom:6.0pt'>If this method is called
asynchronously (which is the default choice), when the connection completes a <b>DPN_MSGID_CONNECT_COMPLETE</b>
message is posted to the application�s message handler. If this method returns
an error, no completion message is posted.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>When this method is called, a <b>DPN_MSGID_INDICATE_CONNECT</b>
message is posted to the host�s message handler. When the host handles this
message, it can specify connection reply data that the player will receive with
the <b>DPN_MSGID_CONNECT_COMPLETE</b> message. If the host accepts the
connection, the connection reply data might contain custom startup information.
If the connection was rejected, the connection reply data might contain an
explanation of the rejection.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>You must call <b>IDirectPlay8Peer::Close</b>
to end the connection to the host.</p>

<p class=Nh>Note</p>

<p class=Np1>If you set the DPNCONNECT_OKTOQUERYFORADDRESSING flag in <i>dwFlags</i>,
the service provider may attempt to display a dialog box to ask the user to
complete the address information. You must have a visible window present when
the service provider tries to display the dialog box, or your application will
lock.</p>

<p class=Rmh style='page-break-after:avoid;background:#FFFFBA'><span
style='color:black'>Requirements </span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'><b>&nbsp;&nbsp;Windows NT/2000: </b>Available
as a redistributable for Windows 2000 and later.<br>
<b>&nbsp;&nbsp;Windows 95/98: </b>Available as a redistributable for Windows 95
and later.<br>
<b>&nbsp;&nbsp;Header: </b>Declared in Dplay8.h.</p>

<p class=Rh2 style='page-break-after:avoid'>IDirectPlay8Peer::CreateGroup</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Creates a group in the current
session. A group is a logical collection of players.</p>

<p class=Nh>Note</p>

<p class=Np1>Multicasting is not supported for this release.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>When this method is called, all
peers connected to the application receive a <b>DPN_MSGID_CREATE_GROUP</b>
system message.</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>HRESULT CreateGroup(</b></p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>const DPN_GROUP_INFO *const</b> <i>pdpnGroupInfo</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>VOID *const</b> <i>pvGroupContext</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>VOID *const</b> <i>pvAsyncContext</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>DPNHANDLE *const</b> <i>phAsyncHandle</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>const DWORD</b> <i>dwFlags</i></p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>);</b></p>

<p class=Rmh style='page-break-after:avoid'>Parameters</p>

<p class=Term1><i>pdpnGroupInfo</i></p>

<p class=Def1>Pointer to a <b>DPN_GROUP_INFO</b> structure that contains the
group description.</p>

<p class=Term1><i>pvGroupContext</i></p>

<p class=Def1>Pointer to the group�s context value. This value is preset when
the local application�s message handler receives the associated
DPN_MSGID_CREATE_GROUP message. This parameter is optional and may be set to
NULL.</p>

<p class=Term1><i>pvAsyncContext</i></p>

<p class=Def1>Pointer to the user-supplied context, which is returned in the <b>pvUserContext</b>
member of the <b>DPN_MSGID_ASYNC_OP_COMPLETE</b> system message. This parameter
is optional and may be set to NULL.</p>

<p class=Term1><i>phAsyncHandle</i></p>

<p class=Def1>A <b>DPNHANDLE</b>. A value will be returned. However, Microsoft<span
style='font-size:7.0pt'>�</span> DirectPlay<span style='font-size:7.0pt'>�</span>
8.0 does not permit cancellation of this operation, so the value cannot be
used.</p>

<p class=Term1><i>dwFlags</i></p>

<p class=Def1>Flag that controls how this method is processed. The following
flag can be set for this method.</p>

<p class=Term2>DPNCREATEGROUP_SYNC</p>

<p class=Def2>Causes the method to process synchronously.</p>

<p class=Rmh style='page-break-after:avoid'>Return Values</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Returns S_OK if this method is
processed synchronously and is successful. By default, this method is run
asynchronously and normally returns DPNSUCCESS_PENDING. It can also return the
following error value.</p>

<table class=MsoNormalTable border=0 cellspacing=0 cellpadding=0
 style='border-collapse:collapse'>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_INVALIDFLAGS</p>
  </td>
 </tr>
</table>

<p class=Tes>&nbsp;</p>

<p class=Rmh style='page-break-after:avoid'>Remarks</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Microsoft<span style='font-size:
7.0pt'>�</span> DirectPlay<span style='font-size:7.0pt'>�</span> does not
maintain hierarchical groups because these can easily be implemented with flat
groups and expeditious use of the group data.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>All peers receive a <b>DPN_MSGID_CREATE_GROUP</b>
message when this method is called.</p>

<p class=Rmh style='page-break-after:avoid;background:#FFFFBA'><span
style='color:black'>Requirements </span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'><b>&nbsp;&nbsp;Windows NT/2000: </b>Available
as a redistributable for Windows 2000 and later.<br>
<b>&nbsp;&nbsp;Windows 95/98: </b>Available as a redistributable for Windows 95
and later.<br>
<b>&nbsp;&nbsp;Header: </b>Declared in Dplay8.h.</p>

<p class=Rh2 style='page-break-after:avoid'>IDirectPlay8Peer::DestroyPeer</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Deletes a peer from the session.</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>HRESULT DestroyPeer(</b></p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>const DPNID</b> <i>dpnidClient</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>void *const</b> <i>pDestroyInfo</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>const DWORD</b> <i>dwDestroyInfoSize</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>const DWORD</b> <i>dwFlags</i></p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>);</b></p>

<p class=Rmh style='page-break-after:avoid'>Parameters</p>

<p class=Term1><i>dpnidClient</i></p>

<p class=Def1>Variable of type <b>DPNID</b> that specifies the identifier of
the peer to delete.</p>

<p class=Term1><i>pDestroyInfo</i></p>

<p class=Def1>Pointer to a value that describes additional delete data
information.</p>

<p class=Term1><i>dwDestroyInfoSize</i></p>

<p class=Def1>Variable of type <b>DWORD</b> that specifies the size of the data
contained in the <i>pDestroyInfo</i> parameter.</p>

<p class=Term1><i>dwFlags</i></p>

<p class=Def1>Reserved. Must be 0.</p>

<p class=Rmh style='page-break-after:avoid'>Return Values</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Returns S_OK if successful, or
one of the following error values.</p>

<table class=MsoNormalTable border=0 cellspacing=0 cellpadding=0
 style='border-collapse:collapse'>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_INVALIDPARAM</p>
  </td>
 </tr>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_INVALIDPLAYER</p>
  </td>
 </tr>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_NOTHOST</p>
  </td>
 </tr>
</table>

<p class=Tes>&nbsp;</p>

<p class=Rmh style='page-break-after:avoid'>Remarks</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>A player can only be deleted by
the session host. The deleted player will be notified through a <b>DPN_MSGID_TERMINATE_SESSION</b>
message. The structure associated with the message will contain the data passed
through the <i>pDestroyInfo </i>parameter. If any other session member calls
this method, it will fail, and return DPNERR_NOTHOST.</p>

<p class=Rmh style='page-break-after:avoid;background:#FFFFBA'><span
style='color:black'>Requirements </span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'><b>&nbsp;&nbsp;Windows NT/2000: </b>Available
as a redistributable for Windows 2000 and later.<br>
<b>&nbsp;&nbsp;Windows 95/98: </b>Available as a redistributable for Windows 95
and later.<br>
<b>&nbsp;&nbsp;Header: </b>Declared in Dplay8.h.</p>

<p class=Rh2 style='page-break-after:avoid'>IDirectPlay8Peer::DestroyGroup</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Deletes a group created by the <b>IDirectPlay8Peer::CreateGroup</b>
method. This method can be called by any peer in the session.</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>HRESULT DestroyGroup(</b></p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>const DPNID</b> <i>idGroup</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>PVOID</b> <b>const </b><i>pvAsyncContext</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>DPNHANDLE *const</b> <i>phAsyncHandle</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>const DWORD</b> <i>dwFlags</i></p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>);</b></p>

<p class=Rmh style='page-break-after:avoid'>Parameters</p>

<p class=Term1><i>idGroup</i></p>

<p class=Def1>Variable of type <b>DPNID</b> that should be set to the
identifier of the group to be deleted.</p>

<p class=Term1><i>pvAsyncContext</i></p>

<p class=Def1>Pointer to the user-supplied context, which is returned in the <b>pvUserContext</b>
member of the <b>DPN_MSGID_ASYNC_OP_COMPLETE</b> system message. This parameter
is optional and may be set to NULL.</p>

<p class=Term1><i>phAsyncHandle</i></p>

<p class=Def1>A <b>DPNHANDLE</b>. A value will be returned. However, Microsoft<span
style='font-size:7.0pt'>�</span> DirectPlay<span style='font-size:7.0pt'>�</span>
8.0 does not permit cancellation of this operation, so the value cannot be
used.</p>

<p class=Term1><i>dwFlags</i></p>

<p class=Def1>Flag that controls how this method is processed. The following
flag can be set for this method.</p>

<p class=Term2>DPNDESTROYGROUP_SYNC</p>

<p class=Def2>Causes the method to process synchronously.</p>

<p class=Rmh style='page-break-after:avoid'>Return Values</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Returns S_OK if this method is
processed synchronously and is successful. By default, this method is run
asynchronously and normally returns DPNSUCCESS_PENDING. It can also return one
of the following error values.</p>

<table class=MsoNormalTable border=0 cellspacing=0 cellpadding=0
 style='border-collapse:collapse'>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_INVALIDFLAGS</p>
  </td>
 </tr>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_INVALIDGROUP</p>
  </td>
 </tr>
</table>

<p class=Tes>&nbsp;</p>

<p class=Rmh style='page-break-after:avoid;background:#FFFFBA'><span
style='color:black'>Requirements </span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'><b>&nbsp;&nbsp;Windows NT/2000: </b>Available
as a redistributable for Windows 2000 and later.<br>
<b>&nbsp;&nbsp;Windows 95/98: </b>Available as a redistributable for Windows 95
and later.<br>
<b>&nbsp;&nbsp;Header: </b>Declared in Dplay8.h.</p>

<p class=Rh2 style='page-break-after:avoid'>IDirectPlay8Peer::EnumPlayersAndGroups</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Retrieves a list of all the
player and/or group identifiers for the session.</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>HRESULT EnumPlayersAndGroups(</b></p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>DPNID *const</b> <i>prgdpnid</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>DWORD *const</b> <i>pcdpnid</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>const DWORD</b> <i>dwFlags</i></p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>);</b></p>

<p class=Rmh style='page-break-after:avoid'>Parameters</p>

<p class=Term1><i>prgdpnid</i></p>

<p class=Def1>Pointer to an array that will be filled with the session�s group
and/or player identifiers.</p>

<p class=Term1><i>pcdpnid</i></p>

<p class=Def1>Pointer to a variable of type <b>DWORD</b> that specifies the
number of identifiers that can be contained in the buffer pointed to by <i>prgdpnid</i>.
If the buffer is too small, this method returns DPNERR_BUFFERTOOSMALL and this
parameter contains the number of entries that are required.</p>

<p class=Term1><i>dwFlags</i></p>

<p class=Def1>Flag that describes enumeration behavior. You can set one or both
of the following flags. </p>

<p class=Term2>DPNENUM_PLAYERS</p>

<p class=Def2>Return a list of player identifiers.</p>

<p class=Term2>DPNENUM_GROUPS</p>

<p class=Def2>Return a list of group identifiers.</p>

<p class=Rmh style='page-break-after:avoid'>Return Values</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Returns S_OK if successful, or
one of the following error values. </p>

<table class=MsoNormalTable border=0 cellspacing=0 cellpadding=0
 style='border-collapse:collapse'>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_BUFFERTOOSMALL</p>
  </td>
 </tr>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_INVALIDFLAGS</p>
  </td>
 </tr>
</table>

<p class=Tes>&nbsp;</p>

<p class=Rmh style='page-break-after:avoid'>Remarks</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Because group and player
information changes frequently, the required buffer size returned may change
between subsequent calls. Check and reallocate the buffer until the method
succeeds.</p>

<p class=Rmh style='page-break-after:avoid;background:#FFFFBA'><span
style='color:black'>Requirements </span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'><b>&nbsp;&nbsp;Windows NT/2000: </b>Available
as a redistributable for Windows 2000 and later.<br>
<b>&nbsp;&nbsp;Windows 95/98: </b>Available as a redistributable for Windows 95
and later.<br>
<b>&nbsp;&nbsp;Header: </b>Declared in Dplay8.h.</p>

<p class=Rh2 style='page-break-after:avoid'>IDirectPlay8Peer::EnumGroupMembers</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Retrieves a list of all players
in a group.</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>HRESULT EnumGroupMembers(</b></p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>const DPNID</b> <i>dpnid</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>DPNID *const</b> <i>prgdpnid</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>DWORD *const</b> <i>pcdpnid</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>const DWORD</b> <i>dwFlags</i></p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>);</b></p>

<p class=Rmh style='page-break-after:avoid'>Parameters</p>

<p class=Term1><i>dpnid</i></p>

<p class=Def1>Variable of type <b>DPNID</b> that specifies the group that
contains the players to enumerate.</p>

<p class=Term1><i>prgdpnid</i></p>

<p class=Def1>Pointer to an array that will contain the identifiers of the
group�s players.</p>

<p class=Term1><i>pcdpnid</i></p>

<p class=Def1>Pointer to a variable of type <b>DWORD</b> that specifies the
number of identifiers that can be contained in the buffer pointed to by <i>dpnid</i>.
If the buffer is too small, this method returns DPNERR_BUFFERTOOSMALL and this
parameter contains the number of entries that are required.</p>

<p class=Term1><i>dwFlags</i></p>

<p class=Def1>Reserved. Must be 0.</p>

<p class=Rmh style='page-break-after:avoid'>Return Values</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Returns S_OK if successful, or
one of the following error values. </p>

<table class=MsoNormalTable border=0 cellspacing=0 cellpadding=0
 style='border-collapse:collapse'>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_BUFFERTOOSMALL</p>
  </td>
 </tr>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_INVALIDFLAGS</p>
  </td>
 </tr>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_INVALIDGROUP</p>
  </td>
 </tr>
</table>

<p class=Tes>&nbsp;</p>

<p class=Rmh style='page-break-after:avoid'>Remarks</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Because player information
changes frequently, the required buffer size returned may change between
subsequent calls. Check and reallocate the buffer until the method succeeds.</p>

<p class=Rmh style='page-break-after:avoid;background:#FFFFBA'><span
style='color:black'>Requirements </span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'><b>&nbsp;&nbsp;Windows NT/2000: </b>Available
as a redistributable for Windows 2000 and later.<br>
<b>&nbsp;&nbsp;Windows 95/98: </b>Available as a redistributable for Windows 95
and later.<br>
<b>&nbsp;&nbsp;Header: </b>Declared in Dplay8.h.</p>

<p class=Rh2 style='page-break-after:avoid'>IDirectPlay8Peer::EnumHosts</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Enumerates applications that
host Microsoft<span style='font-size:7.0pt'>�</span> DirectPlay<span
style='font-size:7.0pt'>�</span> games. When an application is found that meets
the enumeration criteria, the application�s message handler is called with a <b>DPN_MSGID_ENUM_HOSTS_RESPONSE</b>
system message. The message contains a <b>DPN_APPLICATION_DESC</b> structure
describing the applications found.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Any number of enumerations can
be run concurrently. The <i>pvUserContext</i> value is provided in the message
handler to help differentiate replies to different enumerations.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Because of the variation in the
number of ways enumeration can happen, an application should not attempt to
specify <i>dwEnumPeriod, dwRetryInterval,</i> or <i>dwTimeOut</i> unless the
application has some specific media knowledge.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>The default enumeration count
and timeout values will cause <b>EnumHosts</b> to complete within a reasonable
amount of time. These values are set by the service provider, and can be
obtained by calling <b>IDirectPlay8Peer::GetSPCaps</b>. Asynchronous
enumerations can be stopped at any time by calling <b>IDirectPlay8Peer::CancelAsyncOperation
</b>and either passing the handle returned in the <i>pAsyncHandle </i>parameter
or setting the DPENUM_CANCEL flag in the <i>dwFlags</i> parameter. An
enumeration can also be stopped by returning anything other than S_OK from the
message handler.</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>HRESULT EnumHosts(</b></p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>PDPN_APPLICATION_DESC const</b> <i>pApplicationDesc</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>IDirectPlay8Address *const</b> <i>pdpaddrHost</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>IDirectPlay8Address *const</b> <i>pdpaddrDeviceInfo</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>PVOID const</b> <i>pvUserEnumData</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>const DWORD</b> <i>dwUserEnumDataSize</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>const DWORD</b> <i>dwEnumCount</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>const DWORD</b> <i>dwRetryInterval</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>const DWORD</b> <i>dwTimeOut</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>PVOID const</b> <i>pvUserContext</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>HANDLE *const</b> <i>pAsyncHandle</i></p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>const DWORD</b> <i>dwFlags</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>);</b></p>

<p class=Rmh style='page-break-after:avoid'>Parameters</p>

<p class=Term1><i>pApplicationDesc</i></p>

<p class=Def1>Pointer to a <b>DPN_APPLICATION_DESC</b> structure that specifies
which application hosts to enumerate. You must set the <i>pApplicationDesc</i>.dwSize
member to the appropriate value. To reduce the number of responses, set <i>pApplicationDesc</i>.guidApplication
to the GUID of the application to be found. If this member is not set, the
search will include all applications. </p>

<p class=Term1><i>pdpaddrHost</i></p>

<p class=Def1>Pointer to an <b>IDirectPlay8Address</b> object that specifies
the address of the computer that is hosting the application. If you specify
NULL, DirectPlay will create an address. By default, DirectPlay will create the
address from the <i>pdpaddrDeviceInfo</i> parameter. If you set the
DPNENUMHOSTS_OKTOQUERYFORADDRESSING flag in <i>dwFlags</i>, the user can be
queried for address information.</p>

<p class=Term1><i>pdpaddrDeviceInfo</i></p>

<p class=Def1>Pointer to an <b>IDirectPlay8Address</b> object that specifies
the service provider and local device settings to use when enumerating.</p>

<p class=Term1><i>pvUserEnumData</i></p>

<p class=Def1>Pointer to a block of data that is sent in the enumeration
request to the host. The size of the data is limited depending on the network
type. Call <b>IDirectPlay8Peer::GetSPCaps</b> to obtain the exact value.</p>

<p class=Term1><i>dwUserEnumDataSize</i></p>

<p class=Def1>Variable of type <b>DWORD</b> that specifies the size of the data
pointed at in the <i>pvUserEnumData</i> parameter.</p>

<p class=Term1><i>dwEnumCount</i></p>

<p class=Def1>Value specifying how many times that the enumeration data will be
sent. Set this parameter to zero to use the default value. You can obtain the
default value for <i>dwEnumCount</i> by calling <b>IDirectPlay8Peer::GetSPCaps</b>.
If <i>dwEnumCount </i>is set to INFINITE, the enumeration will continue until
canceled.</p>

<p class=Term1><i>dwRetryInterval</i></p>

<p class=Def1>Value specifying how many milliseconds between enumeration
retries. Set this parameter to zero to use the default value. You can obtain
the default value for <i>dwRetryInterval </i>by calling <b>IDirectPlay8Peer::GetSPCaps</b>.</p>

<p class=Term1><i>dwTimeOut</i></p>

<p class=Def1>Variable of type <b>DWORD</b> that specifies the number of
milliseconds that DirectPlay will wait for replies after the last enumeration
is sent. Set this parameter to zero to use the default value. You can obtain
the default value for <i>dwTimeOut </i>by calling <b>IDirectPlay8Peer::GetSPCaps</b>.
If INFINITE is specified, the enumeration continues until it is canceled. </p>

<p class=Term1><i>pvUserContext</i></p>

<p class=Def1>Context that is provided in the peer�s message handler when it is
called with responses to the enumeration. This can be useful to differentiate
replies from concurrent enumerations.</p>

<p class=Term1><i>pAsyncHandle</i></p>

<p class=Def1>A <b>DPNHANDLE</b>.<b> </b>When the method returns, <i>phAsyncHandle</i>
will point to a handle that you can pass to <b>IDirectPlay8Peer::CancelAsyncOperation</b>
to cancel the operation. This parameter must be set to NULL if you set the
DPNENUMHOSTS_SYNC flag in <i>dwFlags.</i></p>

<p class=Term1><i>dwFlags</i></p>

<p class=Def1>The following flags can be set.</p>

<p class=Term2>DPNENUMHOSTS_SYNC</p>

<p class=Def2>Causes the method to process synchronously.</p>

<p class=Term2>DPNENUMHOSTS_OKTOQUERYFORADDRESSING</p>

<p class=Def2>Setting this flag will display a standard DirectPlay<span
style='font-size:7.0pt'>�</span> dialog box, which queries the user for more
information if not enough information is passed in this method.</p>

<p class=Term2>DPNENUMHOSTS_NOBROADCASTFALLBACK</p>

<p class=Def2>If the service provider supports broadcasting, setting this flag
will disable the broadcast capabilities. Check to see if broadcasting is
supported by examining the <b>DPN_SP_CAPS</b> structure before setting this
flag.</p>

<p class=Rmh style='page-break-after:avoid'>Return Values</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Returns S_OK if this method is
processed synchronously and is successful. By default, this method is run
asynchronously and normally returns DPNSUCCESS_PENDING. It can also return one
of the following error values.</p>

<table class=MsoNormalTable border=0 cellspacing=0 cellpadding=0
 style='border-collapse:collapse'>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_INVALIDDEVICEADDRESS</p>
  </td>
 </tr>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_INVALIDFLAGS</p>
  </td>
 </tr>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_INVALIDHOSTADDRESS</p>
  </td>
 </tr>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_INVALIDPARAM</p>
  </td>
 </tr>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_ENUMQUERYTOOLARGE</p>
  </td>
 </tr>
</table>

<p class=Tes>&nbsp;</p>

<p class=Rmh style='page-break-after:avoid'>Remarks</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>If you set the
DPNENUMHOSTS_OKTOQUERYFORADDRESSING flag in <i>dwFlags</i>, the service
provider may attempt to display a dialog box to ask the user to complete the
address information. You must have a visible window present when the service
provider tries to display the dialog box, or your application will lock.</p>

<p class=Rmh style='page-break-after:avoid;background:#FFFFBA'><span
style='color:black'>Requirements </span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'><b>&nbsp;&nbsp;Windows NT/2000: </b>Available
as a redistributable for Windows 2000 and later.<br>
<b>&nbsp;&nbsp;Windows 95/98: </b>Available as a redistributable for Windows 95
and later.<br>
<b>&nbsp;&nbsp;Header: </b>Declared in Dplay8.h.</p>

<p class=Rh2 style='page-break-after:avoid'>IDirectPlay8Peer::EnumServiceProviders</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Enumerates all the registered
service providers available to the application.</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>HRESULT EnumServiceProviders(</b></p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>const GUID *const</b> <i>pguidServiceProvider</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>const GUID *const</b> <i>pguidApplication</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>const DPN_SERVICE_PROVIDER_INFO
*const</b> <i>pSPInfoBuffer</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>DWORD *const</b> <i>pcbEnumData</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>DWORD *const</b> <i>pcReturned</i></p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>constDWORD</b> <i>dwFlags</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>);</b></p>

<p class=Rmh style='page-break-after:avoid'>Parameters</p>

<p class=Term1><i>pguidServiceProvider</i></p>

<p class=Def1>Pointer to a variable of type GUID that specifies a service
provider. This optional parameter forces the enumeration of subdevices for the
specified service provider. You should normally set this value to NULL, to
enumerate all available service providers.</p>

<p class=Term1><i>pguidApplication</i></p>

<p class=Def1>Pointer to a variable of type GUID that specifies an application.
If a pointer is passed in this parameter, only service providers who can be
connected by the application are enumerated. You can also pass NULL to
enumerate all the registered service providers for the system.</p>

<p class=Term1><i>pSPInfoBuffer</i></p>

<p class=Def1>Pointer to an array of <b>DPN_SERVICE_PROVIDER_INFO</b>
structures that will be filled with service provider information.</p>

<p class=Term1><i>pcbEnumData</i></p>

<p class=Def1>Pointer to <b>DWORD</b> that is filled with the size of the <i>pEnumData</i>
buffer if the buffer is too small.</p>

<p class=Term1><i>pcReturned</i></p>

<p class=Def1>Pointer to a variable of type <b>DWORD</b> that specifies the
number of <b>DPN_SERVICE_PROVIDER_INFO</b> structures returned in the <i>pcbEnumData</i>
array.</p>

<p class=Term1><i>dwFlags</i></p>

<p class=Def1>The following flag can be specified.</p>

<p class=Term2>DPNENUMSERVICEPROVIDERS_ALL</p>

<p class=Def2>Enumerates all the registered service providers for the system,
including those that are not available to the application or do not have
devices installed.</p>

<p class=Rmh style='page-break-after:avoid'>Return Values</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Returns S_OK if successful, or
one of the following error values. </p>

<table class=MsoNormalTable border=0 cellspacing=0 cellpadding=0
 style='border-collapse:collapse'>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_BUFFERTOOSMALL</p>
  </td>
 </tr>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_INVALIDPARAM</p>
  </td>
 </tr>
</table>

<p class=Tes>&nbsp;</p>

<p class=Rmh style='page-break-after:avoid'>Remarks</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Call this method initially by
specifying NULL in the <i>pguidServiceProvider</i> parameter to determine the
base service providers available to the system. Specific devices for a service
provider can then be obtained by passing a pointer to a service provider GUID
in the <i>pguidServiceProvider</i>. This is useful, for example, when using the
Modem Connection for Microsoft<span style='font-size:7.0pt'>�</span> DirectPlay<span
style='font-size:7.0pt'>�</span> service provider. You can choose different
modems for dialing out and specific modems for hosting.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>If the <i>pcbEnumData </i>buffer
is not big enough to hold the requested service provider information, the
method returns DPNERR_BUFFERTOOSMALL and the p<i>cbEnumData</i> parameter
contains the required buffer size. Typically, the best strategy is to call the
method once with a zero-length buffer to determine the required size. Then call
it again with the appropriate-sized buffer. </p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Normally, this method will
return only those service providers that can be used by the application. For
example, if the IPX networking protocol is not installed, DirectPlay will not
return the IPX service provider. To have DirectPlay return all service providers,
even those that cannot be used by the application, set the
DPNENUMSERVICEPROVIDERS_ALL flag in <i>dwFlags.</i></p>

<p class=Rmh style='page-break-after:avoid;background:#FFFFBA'><span
style='color:black'>Requirements </span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'><b>&nbsp;&nbsp;Windows NT/2000: </b>Available
as a redistributable for Windows 2000 and later.<br>
<b>&nbsp;&nbsp;Windows 95/98: </b>Available as a redistributable for Windows 95
and later.<br>
<b>&nbsp;&nbsp;Header: </b>Declared in Dplay8.h.</p>

<p class=Rh2 style='page-break-after:avoid'>IDirectPlay8Peer::GetApplicationDesc</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Retrieves the full application
description for the connected application.</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>HRESULT GetApplicationDesc(</b></p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>DPN_APPLICATION_DESC *const</b> <i>pAppDescBuffer</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>DWORD *const</b> <i>pcbDataSize</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>const DWORD</b> <i>dwFlags</i></p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>);</b></p>

<p class=Rmh style='page-break-after:avoid'>Parameters</p>

<p class=Term1><i>pAppDescBuffer</i></p>

<p class=Def1>Pointer to a <b>DPN_APPLICATION_DESC</b> structure where the
application description data is to be written. Set this parameter to NULL to
request only the size of data. If <i>pAppDescBuffer </i>is not set to NULL, you
must set the <i>pAppDescBuffer.</i>dwSize member to an appropriate value. The <i>pcbDataSize</i>
parameter is set to the size required to hold the data. </p>

<p class=Term1><i>pcbDataSize</i></p>

<p class=Def1>Pointer to a variable of type <b>DWORD</b> that is initialized to
the size of the buffer before calling this method. After the method returns,
this parameter is set to the size, in bytes, of the session data. If the buffer
is too small, this method returns the DPNERR_BUFFERTOOSMALL error value, and
this parameter is set to the buffer size required. If this parameter is NULL,
the method returns DPNERR_INVALIDPARAM. </p>

<p class=Term1><i>dwFlags</i></p>

<p class=Def1>Reserved. Must be 0.</p>

<p class=Rmh style='page-break-after:avoid'>Return Values</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Returns S_OK if successful, or
one of the following error values. </p>

<table class=MsoNormalTable border=0 cellspacing=0 cellpadding=0
 style='border-collapse:collapse'>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_BUFFERTOOSMALL</p>
  </td>
 </tr>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_INVALIDFLAGS</p>
  </td>
 </tr>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_INVALIDPARAM</p>
  </td>
 </tr>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_NOCONNECTION</p>
  </td>
 </tr>
</table>

<p class=Tes>&nbsp;</p>

<p class=Rmh style='page-break-after:avoid'>Remarks</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Call this method initially by
passing NULL in the <i>pAppDescBuffer</i> parameter to obtain the size of the
required buffer. When you call the method a second time to fill the buffer, be
sure to set the structures <b>dwSize</b> member to the appropriate value.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>The returned
DPN_APPLICATION_DESC structure will have the <b>guidInstance</b>, <b>guidApplication</b>,
and <b>pwszSessionName</b> members set. It will not contain information about
other clients that are connected to the session. That information, if
available, can be obtained only from the server application. In particular, the
<b>dwCurrentPlayers</b> member will always be set to 0.</p>

<p class=Rmh style='page-break-after:avoid;background:#FFFFBA'><span
style='color:black'>Requirements </span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'><b>&nbsp;&nbsp;Windows NT/2000: </b>Available
as a redistributable for Windows 2000 and later.<br>
<b>&nbsp;&nbsp;Windows 95/98: </b>Available as a redistributable for Windows 95
and later.<br>
<b>&nbsp;&nbsp;Header: </b>Declared in Dplay8.h.</p>

<p class=Rh2 style='page-break-after:avoid'>IDirectPlay8Peer::GetCaps</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Retrieves the <b>DPN_CAPS</b>
structure for the current interface.</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>HRESULT GetCaps(</b></p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>DPN_CAPS *const</b> <i>pdpnCaps</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>const DWORD</b> <i>dwFlags</i></p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>);</b></p>

<p class=Rmh style='page-break-after:avoid'>Parameters</p>

<p class=Term1><i>pdpnCaps</i></p>

<p class=Def1>Pointer to a <b>DPN_CAPS</b> structure to receive caps
information. You must set the <b>dwSize</b> member of this structure to an
appropriate value.</p>

<p class=Term1><i>dwFlags</i></p>

<p class=Def1>Reserved. Must be 0.</p>

<p class=Rmh style='page-break-after:avoid'>Return Values</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Returns S_OK if successful, or
one of the following error values. </p>

<table class=MsoNormalTable border=0 cellspacing=0 cellpadding=0
 style='border-collapse:collapse'>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_INVALIDOBJECT</p>
  </td>
 </tr>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_INVALIDPARAM</p>
  </td>
 </tr>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_INVALIDPOINTER</p>
  </td>
 </tr>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_UNINITIALIZED</p>
  </td>
 </tr>
</table>

<p class=Tes>&nbsp;</p>

<p class=Rmh style='page-break-after:avoid'>Remarks</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>A successful call to <b>Initialize</b>
must be made before this method can be called.</p>

<p class=Rmh style='page-break-after:avoid;background:#FFFFBA'><span
style='color:black'>Requirements </span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'><b>&nbsp;&nbsp;Windows NT/2000: </b>Available
as a redistributable for Windows 2000 and later.<br>
<b>&nbsp;&nbsp;Windows 95/98: </b>Available as a redistributable for Windows 95
and later.<br>
<b>&nbsp;&nbsp;Header: </b>Declared in Dplay8.h.</p>

<p class=Rh2 style='page-break-after:avoid'>IDirectPlay8Peer::GetConnectionInfo</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Retrieves statistical
information about the connection between the local application and the
specified remote player.</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>HRESULT GetConnectionInfo(</b></p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>const DPNID</b> <i>dpnidEndPoint,</i></p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>DPN_CONNECTION_INFO *const</b> <i>pdnConnectInfo</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>const DWORD</b> <i>dwFlags</i></p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>);</b></p>

<p class=Rmh style='page-break-after:avoid'>Parameters</p>

<p class=Term1><i>dpnidEndPoint</i></p>

<p class=Def1>The DPNID of the remote player whose connection information will
be retrieved.</p>

<p class=Term1><i>pdnConnectInfo</i></p>

<p class=Def1>Pointer to a <b>DPN_CONNECTION_INFO</b> structure to retrieve
information about the specified connection. The <b>dwSize</b> member of this
structure must be set to the size of a <b>DPN_CONNECTION_INFO</b> structure.</p>

<p class=Term1><i>dwFlags</i></p>

<p class=Def1>Reserved. Must be 0.</p>

<p class=Rmh style='page-break-after:avoid'>Return Values</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Returns S_OK if successful, or
one of the following error values. </p>

<table class=MsoNormalTable border=0 cellspacing=0 cellpadding=0
 style='border-collapse:collapse'>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_INVALIDOBJECT</p>
  </td>
 </tr>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_INVALIDPARAM</p>
  </td>
 </tr>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_INVALIDPOINTER</p>
  </td>
 </tr>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_UNINITIALIZED</p>
  </td>
 </tr>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_INVALIDPLAYER</p>
  </td>
 </tr>
</table>

<p class=Tes>&nbsp;</p>

<p class=Rmh style='page-break-after:avoid'>Remarks</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>This method can be called only
after a successful <b>Host</b> or <b>Connect</b> call has completed.</p>

<p class=Rmh style='page-break-after:avoid;background:#FFFFBA'><span
style='color:black'>Requirements </span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'><b>&nbsp;&nbsp;Windows NT/2000: </b>Available
as a redistributable for Windows 2000 and later.<br>
<b>&nbsp;&nbsp;Windows 95/98: </b>Available as a redistributable for Windows 95
and later.<br>
<b>&nbsp;&nbsp;Header: </b>Declared in Dplay8.h.</p>

<p class=Rh2 style='page-break-after:avoid'>IDirectPlay8Peer::GetGroupContext</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Retrieves the group context
value for the specified group.</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>HRESULT GetGroupContext(</b></p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>const DPNID</b> <i>dpnid</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>PVOID *const</b> <i>ppvGroupContext</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>const DWORD </b><i>dwFlags</i></p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>);</b></p>

<p class=Rmh style='page-break-after:avoid'>Parameters</p>

<p class=Term1><i>dpnid</i></p>

<p class=Def1>Variable of type <b>DPNID</b> that specifies the identifier of
the group to retrieve context data for.</p>

<p class=Term1><i>ppvGroupContext</i></p>

<p class=Def1>Pointer to the context value of the group.</p>

<p class=Term1><i>dwFlags</i></p>

<p class=Def1>Reserved. Must be 0.</p>

<p class=Rmh style='page-break-after:avoid'>Return Values</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Returns S_OK if successful, or
one of the following error values.</p>

<table class=MsoNormalTable border=0 cellspacing=0 cellpadding=0
 style='border-collapse:collapse'>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_INVALIDGROUP</p>
  </td>
 </tr>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_INVALIDPARAM</p>
  </td>
 </tr>
</table>

<p class=Tes>&nbsp;</p>

<p class=Rmh style='page-break-after:avoid'>Remarks</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Group context values are set by
pointing the <b>pvGroupContext</b> member of the <b>DPN_MSGID_CREATE_GROUP</b>
system message to the context value data.</p>

<p class=Rmh style='page-break-after:avoid;background:#FFFFBA'><span
style='color:black'>Requirements </span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'><b>&nbsp;&nbsp;Windows NT/2000: </b>Available
as a redistributable for Windows 2000 and later.<br>
<b>&nbsp;&nbsp;Windows 95/98: </b>Available as a redistributable for Windows 95
and later.<br>
<b>&nbsp;&nbsp;Header: </b>Declared in Dplay8.h.</p>

<p class=Rh2 style='page-break-after:avoid'>IDirectPlay8Peer::GetGroupInfo</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Retrieves a block of data
associated with a group, including the group name.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>This method is typically called
after a <b>DPN_MSGID_GROUP_INFO</b> system message is received indicating that
the group data has been modified.</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>HRESULT GetGroupInfo(</b></p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>const DPNID</b> <i>dpnid</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>DPN_GROUP_INFO *const</b> <i>pdpnGroupInfo</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>DWORD *const</b> <i>pdwSize</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>const DWORD</b> <i>dwFlags</i></p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>);</b></p>

<p class=Rmh style='page-break-after:avoid'>Parameters</p>

<p class=Term1><i>dpnid</i></p>

<p class=Def1>Variable of type <b>DPNID</b> that specifies the identifier of
the group whose data block will be retrieved.</p>

<p class=Term1><i>pdpnGroupInfo</i></p>

<p class=Def1>Pointer to a <b>DPN_GROUP_INFO</b> structure that describes the
group data. If <i>pdwSize</i> is not set to NULL, you must set <i>pdpnGroupInfo.</i>dwSize
to the size of a <b>DPN_GROUP_INFO</b> structure.</p>

<p class=Term1><i>pdwSize</i></p>

<p class=Def1>Pointer to a variable of type <b>DWORD</b> that returns the size
of the data in the <i>pdpnGroupInfo</i> parameter. If the buffer is too small,
this method returns DPNERR_BUFFERTOOSMALL and this parameter contains the
required size.</p>

<p class=Term1><i>dwFlags</i></p>

<p class=Def1>Reserved. Set to 0.</p>

<p class=Rmh style='page-break-after:avoid'>Return Values</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Returns S_OK if successful, or
one of the following error values.</p>

<table class=MsoNormalTable border=0 cellspacing=0 cellpadding=0
 style='border-collapse:collapse'>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_BUFFERTOOSMALL</p>
  </td>
 </tr>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_INVALIDFLAGS</p>
  </td>
 </tr>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_INVALIDGROUP</p>
  </td>
 </tr>
</table>

<p class=Tes>&nbsp;</p>

<p class=Rmh style='page-break-after:avoid'>Remarks</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Microsoft<span style='font-size:
7.0pt'>�</span> DirectPlay<span style='font-size:7.0pt'>�</span> returns the <b>DPN_GROUP_INFO</b>
structure, and the pointers assigned to the structure�s <b>pwszName</b> and <b>pvData</b>
members in a contiguous buffer. If the two pointers were set, you must have
allocated enough memory for the structure, plus the two pointers. The most
robust way to use this method is to first call it with <i>pdwSize</i> set to
NULL. When the method returns, <i>pdwSize </i>will point to the correct value.
Use that value to allocate memory for your structure and call the method a
second time to retrieve the information.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>When the method returns, the <b>dwInfoFlags</b>
member of the <b>DPN_GROUP_INFO</b> structure will always have the DPNINFO_DATA
and DPNINFO_NAME flags set, even if the corresponding pointers are set to NULL.
These flags are used when calling <b>IDirectPlay8Peer::SetGroupInfo</b>, to
notify DirectPlay which values have changed.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Transmission of nonstatic
information should be handled with the <b>IDirectPlay8Peer::SendTo</b> method
because of the high cost of using the <b>IDirectPlay8Peer::SetGroupInfo</b>
method.</p>

<p class=Rmh style='page-break-after:avoid;background:#FFFFBA'><span
style='color:black'>Requirements </span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'><b>&nbsp;&nbsp;Windows NT/2000: </b>Available
as a redistributable for Windows 2000 and later.<br>
<b>&nbsp;&nbsp;Windows 95/98: </b>Available as a redistributable for Windows 95
and later.<br>
<b>&nbsp;&nbsp;Header: </b>Declared in Dplay8.h.</p>

<p class=Rh2 style='page-break-after:avoid'>IDirectPlay8Peer::GetLocalHostAddresses</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Retrieves the local addresses
being used to host the session.</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>HRESULT GetLocalHostAddresses(</b></p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>IDirectPlay8Address **const</b> <i>prgpAddress</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>DWORD *const</b> <i>pcAddress</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>const DWORD </b><i>dwFlags</i></p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>);</b></p>

<p class=Rmh style='page-break-after:avoid'>Parameters</p>

<p class=Term1><i>prgpAddress</i></p>

<p class=Def1>A pointer to an array of <b>IDirectPlay8Address</b> objects that
specify the local host addresses. You must release these objects when you no
longer need them, or you will create memory leaks.</p>

<p class=Term1><i>pcAddress</i></p>

<p class=Def1>The maximum number of address objects that can be returned in the
array pointed to by <i>prgpAddress</i>. If the buffer is too small, this method
returns DPNERR_BUFFERTOOSMALL and this parameter contains the required size.</p>

<p class=Term1><i>dwFlags</i></p>

<p class=Def1>Reserved. Must be 0.</p>

<p class=Rmh style='page-break-after:avoid'>Return Values</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Returns S_OK if successful, or
one of the following error values. </p>

<table class=MsoNormalTable border=0 cellspacing=0 cellpadding=0
 style='border-collapse:collapse'>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_BUFFERTOOSMALL</p>
  </td>
 </tr>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_INVALIDOBJECT</p>
  </td>
 </tr>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_INVALIDPARAM</p>
  </td>
 </tr>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_INVALIDPOINTER</p>
  </td>
 </tr>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_UNINITIALIZED</p>
  </td>
 </tr>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_NOTHOST</p>
  </td>
 </tr>
</table>

<p class=Tes>&nbsp;</p>

<p class=Rmh style='page-break-after:avoid'>Remarks</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>The most robust way to use this
method is to call it first with <i>pcAddress </i>set to 0. When the method
returns, <i>pcAddress </i>will point to the correct value, and you can use that
value to call the method a second time to retrieve the information.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>If the caller is not the session
host, the method returns DPNERR_NOTHOST. Use <b>IDirectPlay8Peer::GetPeerAddress</b>
to retrieve the address of a remote player.</p>

<p class=Rmh style='page-break-after:avoid;background:#FFFFBA'><span
style='color:black'>Requirements </span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'><b>&nbsp;&nbsp;Windows NT/2000: </b>Available
as a redistributable for Windows 2000 and later.<br>
<b>&nbsp;&nbsp;Windows 95/98: </b>Available as a redistributable for Windows 95
and later.<br>
<b>&nbsp;&nbsp;Header: </b>Declared in Dplay8.h.</p>

<p class=Rh2 style='page-break-after:avoid'>IDirectPlay8Peer::GetPeerAddress</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Retrieves the address for the
specified player in the session.</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>HRESULT GetPeerAddress(</b></p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>const DPNID </b><i>dpnid</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>IDirectPlay8Address **const </b><i>pAddress</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>const DWORD</b> <i>dwFlags</i></p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>);</b></p>

<p class=Rmh style='page-break-after:avoid'>Parameters</p>

<p class=Term1><i>dpnid</i></p>

<p class=Def1>Variable of type <b>DPNID</b> specifying the identification of
the player.</p>

<p class=Term1><i>pAddress</i></p>

<p class=Def1>Address of a pointer to an <b>IDirectPlay8Address</b> object that
specifies the address of the peer. You must release this object when you no
longer need it.</p>

<p class=Term1><i>dwFlags</i></p>

<p class=Def1>Reserved. Must be 0.</p>

<p class=Rmh style='page-break-after:avoid'>Return Values</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Returns S_OK if successful, or
one of the following error values. </p>

<table class=MsoNormalTable border=0 cellspacing=0 cellpadding=0
 style='border-collapse:collapse'>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_INVALIDOBJECT</p>
  </td>
 </tr>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_INVALIDPLAYER</p>
  </td>
 </tr>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_INVALIDPARAM</p>
  </td>
 </tr>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_INVALIDPOINTER</p>
  </td>
 </tr>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_UNINITIALIZED</p>
  </td>
 </tr>
</table>

<p class=Tes>&nbsp;</p>

<p class=Rmh style='page-break-after:avoid'>Remarks</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Use <b>IDirectPlay8Peer::GetLocalHostAddresses</b>
to retrieve addresses that can be used to connect to the session.</p>

<p class=Rmh style='page-break-after:avoid;background:#FFFFBA'><span
style='color:black'>Requirements </span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'><b>&nbsp;&nbsp;Windows NT/2000: </b>Available
as a redistributable for Windows 2000 and later.<br>
<b>&nbsp;&nbsp;Windows 95/98: </b>Available as a redistributable for Windows 95
and later.<br>
<b>&nbsp;&nbsp;Header: </b>Declared in Dplay8.h.</p>

<p class=Rh2 style='page-break-after:avoid'>IDirectPlay8Peer::GetPeerInfo</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Retrieves peer information set
for the specified peer.</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>HRESULT GetPeerInfo(</b></p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>const DPNID</b> <i>dpnid</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>DPN_PLAYER_INFO *const</b> <i>pdpnPlayerInfo</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>DWORD *const</b> <i>pdwSize</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>const DWORD</b> <i>dwFlags</i></p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>);</b></p>

<p class=Rmh style='page-break-after:avoid'>Parameters</p>

<p class=Term1><i>dpnid</i></p>

<p class=Def1>Variable of type <b>DPNID</b> that specifies the identifier of
the peer whose information will be retrieved.</p>

<p class=Term1><i>pdpnPlayerInfo</i></p>

<p class=Def1>Pointer to a <b>DPN_PLAYER_INFO</b> structure to fill with peer
information. If <i>pdwSize</i> is not set to NULL, you must set <i>pdpnPlayerInfo.</i>dwSize
to the size of a <b>DPN_PLAYER_INFO </b>structure.</p>

<p class=Term1><i>pdwSize</i></p>

<p class=Def1>Pointer to a variable of type <b>DWORD</b> that contains the size
of the peer data returned in the <i>pdpnPlayerInfo </i>parameter. If the buffer
is too small this method returns DPNERR_BUFFERTOOSMALL and this parameter
contains the size of the required buffer.</p>

<p class=Term1><i>dwFlags</i></p>

<p class=Def1>Reserved. Set to 0.</p>

<p class=Rmh style='page-break-after:avoid'>Return Values</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Returns S_OK if successful, or
one of the following error values.</p>

<table class=MsoNormalTable border=0 cellspacing=0 cellpadding=0
 style='border-collapse:collapse'>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_BUFFERTOOSMALL</p>
  </td>
 </tr>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_INVALIDFLAGS</p>
  </td>
 </tr>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_INVALIDPARAM</p>
  </td>
 </tr>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_INVALIDPLAYER</p>
  </td>
 </tr>
</table>

<p class=Tes>&nbsp;</p>

<p class=Rmh style='page-break-after:avoid'>Remarks</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Call this method after the peer
receives a <b>DPN_MSGID_PEER_INFO</b> message from the application, which
indicates a peer has updated their information.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Microsoft<span style='font-size:
7.0pt'>�</span> DirectPlay<span style='font-size:7.0pt'>�</span> returns the <b>DPN_PLAYER_INFO</b>
structure, and the pointers assigned to the structure�s <b>pwszName</b> and <b>pvData</b>
members in a contiguous buffer. If the two pointers were set, you must have
allocated enough memory for the structure, plus the two pointers. The most
robust way to use this method is to first call it with <i>pdwSize</i> set to
NULL. When the method returns, <i>pdwSize </i>will point to the correct value.
Use that value to allocate memory for the structure and call the method a
second time to retrieve the information.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>When the method returns, the <b>dwInfoFlags</b>
member of the <b>DPN_PLAYER_INFO</b> structure will always have the
DPNINFO_DATA and DPNINFO_NAME flags set, even if the corresponding pointers are
set to NULL. These flags are used when calling <b>IDirectPlay8Peer::SetPeerInfo</b>,
to notify DirectPlay of which values have changed.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Transmission of nonstatic
information should be handled with the <b>IDirectPlay8Peer::SendTo</b> method
because of the high cost of using the <b>IDirectPlay8Peer::SetPeerInfo</b>
method.</p>

<p class=Rmh style='page-break-after:avoid;background:#FFFFBA'><span
style='color:black'>Requirements </span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'><b>&nbsp;&nbsp;Windows NT/2000: </b>Available
as a redistributable for Windows 2000 and later.<br>
<b>&nbsp;&nbsp;Windows 95/98: </b>Available as a redistributable for Windows 95
and later.<br>
<b>&nbsp;&nbsp;Header: </b>Declared in Dplay8.h.</p>

<p class=Rh2 style='page-break-after:avoid'>IDirectPlay8Peer::GetPlayerContext</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Retrieves the player context
value for the specified peer.</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>HRESULT GetPlayerContext(</b></p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>const DPNID</b> <i>dpnid</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>PVOID *const</b> <i>ppvPlayerContext</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>const DWORD </b><i>dwFlags</i></p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>);</b></p>

<p class=Rmh style='page-break-after:avoid'>Parameters</p>

<p class=Term1><i>dpnid</i></p>

<p class=Def1>Variable of type <b>DPNID</b> that specifies the identifier of
the player to get context data for.</p>

<p class=Term1><i>ppvPlayerContext</i></p>

<p class=Def1>Pointer to the context data of the peer.</p>

<p class=Term1><i>dwFlags</i></p>

<p class=Def1>Reserved. Must be 0.</p>

<p class=Rmh style='page-break-after:avoid'>Return Values</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Returns S_OK if successful, or
one of the following error values.</p>

<table class=MsoNormalTable border=0 cellspacing=0 cellpadding=0
 style='border-collapse:collapse'>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_INVALIDPARAM</p>
  </td>
 </tr>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_INVALIDPLAYER</p>
  </td>
 </tr>
</table>

<p class=Tes>&nbsp;</p>

<p class=Rmh style='page-break-after:avoid'>Remarks</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Player context values are set by
pointing the <b>pvPlayerContext</b> member of the <b>DPN_MSGID_CREATE_PLAYER</b>
system message to the context value data.</p>

<p class=Rmh style='page-break-after:avoid;background:#FFFFBA'><span
style='color:black'>Requirements </span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'><b>&nbsp;&nbsp;Windows NT/2000: </b>Available
as a redistributable for Windows 2000 and later.<br>
<b>&nbsp;&nbsp;Windows 95/98: </b>Available as a redistributable for Windows 95
and later.<br>
<b>&nbsp;&nbsp;Header: </b>Declared in Dplay8.h.</p>

<p class=Rh2 style='page-break-after:avoid'>IDirectPlay8Peer::GetSendQueueInfo</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Used by the application to
monitor the size of the send queue. Microsoft<span style='font-size:7.0pt'>�</span>
DirectPlay<span style='font-size:7.0pt'>�</span> will not send messages faster
than the receiving computer can process them. As a result, if the sending
computer is sending faster than the receiver can receive, messages accumulate
in the sender�s queue. If the application registers that the send queue is
growing too large, it should slow the rate that messages are sent.</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>HRESULT GetSendQueueInfo(</b></p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>DWORD *const</b> <i>pdwNumMsgs</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>DWORD *const</b> <i>pdwNumBytes</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>const DWORD</b> <i>dwFlags</i></p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>);</b></p>

<p class=Rmh style='page-break-after:avoid'>Parameters</p>

<p class=Term1><i>dpnid</i></p>

<p class=Def1><b>DPNID</b> of the player to get send queue information for.</p>

<p class=Term1><i>pdwNumMsgs</i></p>

<p class=Def1>Pointer to a variable of type <b>DWORD</b> that contains the
number of messages currently queued. This value is optional, and may be set to
NULL.</p>

<p class=Term1><i>pdwNumBytes</i></p>

<p class=Def1>Pointer to a variable of type <b>DWORD</b> that specifies the
total number of bytes of data of the messages currently queued. This value is
optional, and may be set to NULL.</p>

<p class=Term1><i>dwFlags</i></p>

<p class=Def1>You may specify the DPNGETSENDQUEUEINFO_PRIORITY_NORMAL,
DPNGETSENDQUEUEINFO_PRIORITY_HIGH, or DPNGETSENDQUEUEINFO_PRIORITY_LOW flag to
inquire about specific messages of that priority.</p>

<p class=Rmh style='page-break-after:avoid'>Return Values</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Returns S_OK if successful, or
the following error value.</p>

<table class=MsoNormalTable border=0 cellspacing=0 cellpadding=0
 style='border-collapse:collapse'>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_INVALIDPARAM</p>
  </td>
 </tr>
</table>

<p class=Tes>&nbsp;</p>

<p class=Rmh style='page-break-after:avoid'>Remarks</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>You cannot set both <i>pdwNumMsgs
</i>and <i>pdwNumBytes</i> to NULL. At least one of them must be set to a valid
pointer.</p>

<p class=Rmh style='page-break-after:avoid;background:#FFFFBA'><span
style='color:black'>Requirements </span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'><b>&nbsp;&nbsp;Windows NT/2000: </b>Available
as a redistributable for Windows 2000 and later.<br>
<b>&nbsp;&nbsp;Windows 95/98: </b>Available as a redistributable for Windows 95
and later.<br>
<b>&nbsp;&nbsp;Header: </b>Declared in Dplay8.h.</p>

<p class=Rh2 style='page-break-after:avoid'>IDirectPlay8Peer::GetSPCaps</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Retrieves the <b>DPN_SP_CAPS</b>
structure for the specified service provider.</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>HRESULT</b> <b>GetSPCaps(</b></p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>const GUID *const </b><i>pguidSP</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>DPN_SP_CAPS *const</b> <i>pdpnSPCaps,</i></p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>const DWORD</b> <i>dwFlags</i></p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>);</b></p>

<p class=Rmh style='page-break-after:avoid'>Parameters</p>

<p class=Term1><i>pguidSP</i></p>

<p class=Def1>Pointer to a GUID specifying the service provider you want to get
information about.</p>

<p class=Term1><i>pdpnSPCaps</i></p>

<p class=Def1>Pointer to a <b>DPN_SP_CAPS</b> structure to receive the
information about the specified service provider. You must set the <i>pdpnSPCaps.</i>dwSize
member of the structure.</p>

<p class=Term1><i>dwFlags</i></p>

<p class=Def1>Reserved. Must be 0.</p>

<p class=Rmh style='page-break-after:avoid'>Return Values</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Returns S_OK if successful, or
one of the following error values. </p>

<table class=MsoNormalTable border=0 cellspacing=0 cellpadding=0
 style='border-collapse:collapse'>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_INVALIDOBJECT</p>
  </td>
 </tr>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_INVALIDPARAM</p>
  </td>
 </tr>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_INVALIDPOINTER</p>
  </td>
 </tr>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_UNINITIALIZED</p>
  </td>
 </tr>
</table>

<p class=Tes>&nbsp;</p>

<p class=Rmh style='page-break-after:avoid'>Remarks</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>This method retrieves
information about the specified service provider. A successful call to <b>IDirectPlay8Peer::Initialize</b>
must be made before this method can be called.</p>

<p class=Rmh style='page-break-after:avoid;background:#FFFFBA'><span
style='color:black'>Requirements </span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'><b>&nbsp;&nbsp;Windows NT/2000: </b>Available
as a redistributable for Windows 2000 and later.<br>
<b>&nbsp;&nbsp;Windows 95/98: </b>Available as a redistributable for Windows 95
and later.<br>
<b>&nbsp;&nbsp;Header: </b>Declared in Dplay8.h.</p>

<p class=Rh2 style='page-break-after:avoid'>IDirectPlay8Peer::Host</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Creates a new peer-to-peer
session, hosted by the local computer.</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>HRESULT Host(</b></p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>const DPN_APPLICATION_DESC *const</b>
<i>pdnAppDesc</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>IDirectPlay8Address **const</b> <i>prgpDeviceInfo</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>const DWORD</b> <i>cDeviceInfo</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>const DPN_SECURITY_DESC *const</b> <i>pdpSecurity</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>const DPN_SECURITY_CREDENTIALS
*const</b> <i>pdpCredentials</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>VOID *const</b> <i>pvPlayerContext</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>const DWORD</b> <i>dwFlags</i></p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>);</b></p>

<p class=Rmh style='page-break-after:avoid'>Parameters</p>

<p class=Term1><i>pdnAppDesc</i></p>

<p class=Def1>Pointer to a <b>DPN_APPLICATION_DESC</b> structure that describes
the application.</p>

<p class=Term1><i>prgpDeviceInfo</i></p>

<p class=Def1>A pointer to an array of <b>IDirectPlay8Address</b> objects
containing the device addresses that should be used to host the application.
You must release these objects when you no longer need them.</p>

<p class=Term1><i>cDeviceInfo</i></p>

<p class=Def1>Variable of type <b>DWORD</b> that specifies the number of device
address objects in the array pointed to by <i>prgpDeviceInfo</i>.</p>

<p class=Term1><i>pdpSecurity</i></p>

<p class=Def1>Reserved. Must be NULL.</p>

<p class=Term1><i>pdpCredentials</i></p>

<p class=Def1>Reserved. Must be NULL.</p>

<p class=Term1><i>pvPlayerContext</i></p>

<p class=Def1>Pointer to the context value of the local player. This value is
preset when the local computer handles the <b>DPN_MSGID_CREATE_PLAYER</b>
message. This parameter is optional and may be set to NULL.</p>

<p class=Term1><i>dwFlags</i></p>

<p class=Def1>The following flag can be specified.</p>

<p class=Term2>DPNHOST_OKTOQUERYFORADDRESSING</p>

<p class=Def2>Setting this flag will display a standard Microsoft<span
style='font-size:7.0pt'>�</span> DirectPlay<span style='font-size:7.0pt'>�</span>
dialog box, which queries the user for more information if not enough
information is passed in this method.</p>

<p class=Rmh style='page-break-after:avoid'>Return Values</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Returns S_OK if successful, or
the following error value. </p>

<table class=MsoNormalTable border=0 cellspacing=0 cellpadding=0
 style='border-collapse:collapse'>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_DATATOOLARGE</p>
  </td>
 </tr>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_INVALIDPARAM</p>
  </td>
 </tr>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_INVALIDDEVICEADDRESS</p>
  </td>
 </tr>
</table>

<p class=MsoNormal style='margin-bottom:6.0pt'>&nbsp;</p>

<p class=Rmh style='page-break-after:avoid'>Remarks</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>If you set the
DPNHOST_OKTOQUERYFORADDRESSING flag in <i>dwFlags</i>, the service provider may
attempt to display a dialog box to ask the user to complete the address
information. You must have a visible window present when the service provider
tries to display the dialog box, or your application will lock.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>The maximum size of the
application data that you assign to the <b>pvApplicationReservedData</b> member
of the <b>DPN_APPLICATION_DESC</b> structure is limited by the service
provider's Maximum Transmission Unit. If your application data is too large,
the method will fail and return DPNERR_DATATOOLARGE.</p>

<p class=Rmh style='page-break-after:avoid;background:#FFFFBA'><span
style='color:black'>Requirements </span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'><b>&nbsp;&nbsp;Windows NT/2000: </b>Available
as a redistributable for Windows 2000 and later.<br>
<b>&nbsp;&nbsp;Windows 95/98: </b>Available as a redistributable for Windows 95
and later.<br>
<b>&nbsp;&nbsp;Header: </b>Declared in Dplay8.h.</p>

<p class=Rh2 style='page-break-after:avoid'>IDirectPlay8Peer::Initialize</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Registers an entry point in the
peer�s code that receives all the messages from the <b>IDirectPlay8Peer</b>
interface and from remote peers. This method must be called before calling any
other methods of this interface.</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>HRESULT Initialize(</b></p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>PVOID const</b> <i>pvUserContext</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>const PFNDPNMESSAGEHANDLER</b> <i>pfn</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>const DWORD</b> <i>dwFlags</i></p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>);</b></p>

<p class=Rmh style='page-break-after:avoid'>Parameters</p>

<p class=Term1><i>pvUserContext</i></p>

<p class=Def1>Pointer to the user-provided context value in calls to the
message handler. A user-provided context value can be used to differentiate
messages coming from multiple interfaces to a common message handler.</p>

<p class=Term1><i>pfn</i></p>

<p class=Def1>Pointer to a <b>PFNDPNMESSAGEHANDLER</b> callback function that
is used to receive all messages from remote peers and indications of session
changes from the <b>IDirectPlay8Peer</b> interface.</p>

<p class=Term1><i>dwFlags</i></p>

<p class=Def1>You may specify the following flag.</p>

<p class=Term2>DPNINITIALIZE_DISABLEPARAMVAL</p>

<p class=Def2>Passing this flag will disable parameter validation for the current
object.</p>

<p class=Rmh style='page-break-after:avoid'>Return Values</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Returns S_OK if successful, or
one of the following error values.</p>

<table class=MsoNormalTable border=0 cellspacing=0 cellpadding=0
 style='border-collapse:collapse'>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_INVALIDFLAGS</p>
  </td>
 </tr>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_INVALIDPARAM</p>
  </td>
 </tr>
</table>

<p class=Tes>&nbsp;</p>

<p class=Rmh style='page-break-after:avoid'>Remarks</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Call this method first after
using <b>CoCreateInstance</b> to obtain the <b>IDirectPlay8Peer</b> interface.</p>

<p class=Rmh style='page-break-after:avoid;background:#FFFFBA'><span
style='color:black'>Requirements </span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'><b>&nbsp;&nbsp;Windows NT/2000: </b>Available
as a redistributable for Windows 2000 and later.<br>
<b>&nbsp;&nbsp;Windows 95/98: </b>Available as a redistributable for Windows 95
and later.<br>
<b>&nbsp;&nbsp;Header: </b>Declared in Dplay8.h.</p>

<p class=Rh2 style='page-break-after:avoid'>IDirectPlay8Peer::RegisterLobby</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Allows launched applications to
automatically propagate game status to the lobby.</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>HRESULT RegisterLobby(</b></p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>const DPNHANDLE </b><i>dpnHandle</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>IDirectPlay8LobbiedApplication
*const</b> <i>pIDP8LobbiedApplication</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>const DWORD</b> <i>dwFlags</i></p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>);</b></p>

<p class=Rmh style='page-break-after:avoid'>Parameters</p>

<p class=Term1><i>dpnHandle</i></p>

<p class=Def1>The connection handle used when making the calls to <b>IDirectPlay8LobbiedApplication::UpdateStatus</b>.</p>

<p class=Term1><i>pIDP8LobbiedApplication</i></p>

<p class=Def1>Pointer to the <b>IDirectPlay8LobbiedApplication</b> object that
specifies the application.</p>

<p class=Term1><i>dwFlags</i></p>

<p class=Def1>One of the following flags:</p>

<p class=Term2>DPNLOBBY_REGISTER</p>

<p class=Def2>Registers the lobby with the application.</p>

<p class=Term2>DPNLOBBY_UNREGISTER</p>

<p class=Def2>Unregisters the lobby with the application.</p>

<p class=Rmh style='page-break-after:avoid'>Return Values</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Returns S_OK if successful, or
the following error value.</p>

<table class=MsoNormalTable border=0 cellspacing=0 cellpadding=0
 style='border-collapse:collapse'>
 <tr>
  <td width=464 valign=top style='width:348.0pt;padding:0in 0in 0in 0in'>
  <p class=Tpf>DPNERR_INVALIDPARAM</p>
  </td>
 </tr>
</table>

<p class=Rmh style='page-break-after:avoid;background:#FFFFBA'><span
style='color:black'>Requirements </span></p>

<p class=MsoNormal style='margin-bottom:6.0pt'><b>&nbsp;&nbsp;Windows NT/2000: </b>Available
as a redistributable for Windows 2000 and later.<br>
<b>&nbsp;&nbsp;Windows 95/98: </b>Available as a redistributable for Windows 95
and later.<br>
<b>&nbsp;&nbsp;Header: </b>Declared in Dplay8.h.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>&nbsp;</p>

<p class=Rh2 style='page-break-after:avoid'>IDirectPlay8Peer::RemovePlayerFromGroup</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>Removes a peer from a group.</p>

<p class=MsoNormal style='margin-bottom:6.0pt'>When this method is called all
peers connected to the application receive a <b>DPN_MSGID_REMOVE_PLAYER_FROM_GROUP</b>
message.</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>HRESULT RemovePlayerFromGroup(</b></p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>const DPNID</b> <i>idGroup</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>const DPNID</b> <i>idClient</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>PVOID const</b> <i>pvAsyncContext</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bottom:.0001pt'><b>DPNHANDLE *const</b> <i>phAsyncHandle</i>,</p>

<p class=ExSyn style='margin-top:0in;margin-right:6.0pt;margin-bottom:0in;
margin-left:6.0pt;margin-bot