## Raptor Project Setup
`gml-raptor` is not "just a library". It is a complete framework for professional game development.\
This means, you start a "raptor-project", you do not "just include raptor into your game".

You have several choices, when setting up a raptor project:

* Use the GameMaker project template that comes with the release of raptor (the classic way)

* Create a repository on github and select `gml-raptor` as repository template. This will give you a perfectly set up project directly in your new repo. This is the recommended way.

* Create a `fork` of the raptor repository. This is similar to creating from the repository template, but it also allows you to simply _merge raptor updates_ by updating your fork! **Be aware, that forking on Github does not allow you to change the visibility of a repository!** This means, forking from the public `gml-raptor` repository, will make your repository also public and you can't change it. Recommended for open source games or game jams.

### Did you fork? Important: Set your upstream!
After cloning the repository, **as your first action**, run the `RaptorSetup` Utility, if you are on Windows or execute the `ux-set-upstream.sh` script, when on Linux or MacOS.!\
In the Setup Utility, make sure, you select `gml-raptor` as the _Upstream_ for your fork.

> [!NOTE]
> To run the setup utility, you need the [Microsoft .net framework 9+](https://dotnet.microsoft.com/en-us/download/dotnet/thank-you/sdk-9.0.301-windows-x64-installer) installed on your machine.

<p align="center"><img src="https://github.com/user-attachments/assets/6b284bb4-742c-49c5-aa1d-8254a91dc7d3" style="display:block; margin:auto; width:600px"></p>

This will configure your fork to have the `gml-raptor` repository as upstream, thus allowing you to update your fork anytime.

> [!NOTE]
> The Setup Utility is available for _Windows only_.

After creating or forking raptor, just start it and configure your project.

It will rename the project, create locale files, adapt encryption settings (if you are using raptor-pro), even does the setup of the `index.html` file for you, if you are planning a browser game. You may start the utility _any time, even midway through development_, to add a locale or change some of the settings.
