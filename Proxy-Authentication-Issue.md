Proxy authentication is not supported for extensions in Visual Studio Code. This is mainly because of the limitations in electron itself. However, the authentication is available for native VSCode features.
Here is VSCode’s  [documentation](https://code.visualstudio.com/docs/setup/network) for proxy support and other related Github issues, 

![image.png](https://images.zenhubusercontent.com/5c1828cfc50615756d6b3d5a/2f642af9-8299-4aa4-9fc4-8c1bca8d0616)

Related Issues:
* [Extension proxy support](https://github.com/microsoft/vscode/issues/12588)
* [http: deal with the lack of http proxy support in node.js core.](https://github.com/nodejs/node/issues/15620)
* [Support authentication with session.resolveProxy()](https://github.com/electron/electron/issues/20215)

So, in cases like these, you have two options. Set the username and password in the environment variables or alternatively set them in the VSCode setting _http.proxyAuthorization_ which is stored in the VSCode settings file. Both the solutions are sub optimal but unfortunately this is the only one available as of today ☹

