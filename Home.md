# Webobjects to Google Webtoolkit (GWT) - Adapter

The google webtoolkit (gwt) is an fantastic framework with a lot of features and additional frameworks. Unfortunately it's temporally only possible to connect the RPC mechanism to a HttpServlet. I'm a developer who uses Apple Webobjects to make my web applications. For those programmers like me was it so far not possible to use those GWT-RPC feature.

I have written an adapter which connect gwt's RPC to Webobjects DirectActions. There are just two jar files you have to put in to your build path wogwtapapter.jar and gwt-user.jar ! You can download the adapter under the attachment section.

How to use the adapter
The usage of the adapter is quit simple. Every Service needs it's own direct action method which instantiate the adapter with the RemoteServiceServlet.

Here an example:

    public class DirectAction extends WODirectAction {

    public DirectAction(WORequest request) {
        super(request);
    }

    public WOActionResults defaultAction() {
        return pageWithName(Main.class.getName());
    }
   
    public WOActionResults userLoginServiceAction() {
        return new GWTActionResult(
                new UserLoginServiceImpl(),
                this.request(),
                "/Library/WebServer/Documents");
        }
    }

In the code example above you can see a direct action called `userLoginServiceAction` which is called by using the url:

http://localhost:8080/cgi-bin/WebObjects/LoginService.woa/wa/userLoginService

During calling the direct action a GWTActionResult is instantiated with

* the RemoteServlet (UserLoginServiceImpl),
* the WORequest object of the DirectAction (this.request())
* and a path value where you have stored your gwt compilation result.

Optionally you can append a WOResponse object to manipulate the response object to your needs. If no response is specified the GWTActionResult is creating one for you.

Ok, so far I described the server side view. One change you have to made to the client is to modify the ServiceDefTarget of the service:

    ServiceDefTarget target = (ServiceDefTarget) loginService;
    target.setServiceEntryPoint(GWT.getHostPageBaseURL() + "LoginService.woa/wa/userLoginService");

The target points to your direct action userLoginServiceAction.

You are free to use nested WOComponents to put in your gwt application. Simple put by gwt needed html elements from the UserLogin.html to your component and adjust the path that the browser can find the javascript files:

    <meta name='gwt:module' content='/com.rbubke.gwt.UserLogin'/>
    <link type="text/css" rel='stylesheet' href='/com.rbubke.gwt.UserLogin/UserLogin.css'/>
    <script language="javascript" src="/com.rbubke.gwt.UserLogin/com.rbubke.gwt.UserLogin.nocache.js"></script>

This is all you have to put on your component page. Maybe you want to put extra stuff for instance history support or specify an id on an element which gwt's RootPanel can get.

In this example my compiled gwt files are stored under the path:

    /Library/WebServer/Documents/com.rbubke.gwt.UserLogin

That's all. If you want for example use the WOSession object of you current session just extend the RemoteServlet with a WOSession member variable and give the session id back to your client which can append the session id to the service target like:

    target.setServiceEntryPoint(target.getServiceEntryPoint() + "?wosid=" + session_id);

The parameter wosid is automatically handled by your application and you have the session object you actually need.

If there are questions you are free to contact me ronny at bubke dot de!

Have a lot of fun.

PS: wogwtadapter is under Apache 2.0 licence!

