To perform the following steps the Groovy plugins must be installed in Eclipse. The Groovy scripts can be executed via **Run As** < **Groovy Script**.

1. First you have to increment the version number of all features and all plugins that changed since the last built. The plugins and features that are not just OSGI bundles of external dependencies are named either **de.bund.bfr....** or **de.nrw....**. The version number of these plugins/features can be changed with the **SetVersionNumber.groovy** script in the **de.bund.bfr.knime.update.p2.deploy** project. After updating the version numbers please commit your changes.

2. Then you have to build the new update site. Therefore open **site.xml** in the **de.bund.bfr.knime.update.p2** and press **Build All**. By doing so **artifacts.jar** and **content.jar** will be updated and all features and plugins with an incremented version number will be built.

3. Afterwards **artifacts.jar**, **content.jar** and all created **jar** files must be uploaded to Bintray. This can be done with the **DeployToBintray.groovy** script in the **de.bund.bfr.knime.update.p2.deploy** project. Adjust the proxy settings if necessary and then just run the script. You must enter your Bintray user name and API key.

4. After uploading to Bintray all generated **jars** except for **artifacts.jar** and **content.jar** can be deleted locally. The updated **artifacts.jar** and **content.jar** must be committed to GitHub.

