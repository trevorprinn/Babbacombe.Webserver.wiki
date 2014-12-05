The Babbacombe webserver is licenced under the LGPL V2.1 licence.

This means that you can distribute and call the library in commercial software without any licence requirements being placed on your application. This is less restrictive than, say, GPL 3 which would require the same licence to be placed on your code, and require you to make all of the code of your application available to customers and allow them to resell it. You do, however, need to supply the source code of the webserver library to anyone you distribute your app to.

It also means that you can modify the webserver and distribute your modified copy with your application, provided that your copy of the library is also licenced with LGPL 2.1 (or a more restrictive licence, such as GPL 3, if you wish). That requires you to distribute your modifications to this library to anyone you distribute your application to.

If you incorporate the library into your own application (rather than calling it as a separate dll) then the LGPL 2.1 licence (at least) will apply to the entire source of your application, or any other library you incorporate it into.

In practice, to supply/distribute the source code, all you need to do is supply a link to it. A link to my repository at http://github.com/trevorprinn/Babbacombe.Webserver is sufficient, together with my copyright notice.

To meet the licence requirements, what I recommend you do is to add a notice along the lines of

> Parts of this application are  
> Copyright © Babbacombe Computers Ltd 2014  
> See http://github.com/trevorprinn/Babbacombe.Webserver  
> for source code and licencing information.

to the About Box in your application, or to the information displayed when a console app is started up. If your application is something like a service that has no UI, then just include the information somewhere in your distribution.

If you are in any doubt about what the licence requires, or if you are developing for an organisation that requires the library to have a different licence, please email me at trev@babbacom.com.