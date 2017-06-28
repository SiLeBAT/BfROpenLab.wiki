# Creating and deploying update site to Bintray

1. First you have to increment the version number of all features and all plugins that changed since the last built. The plugins and features that are not just OSGI bundles of external dependencies are named either **de.bund.bfr....** or **de.nrw....**. The version number of these plugins/features can be set with the **SetVersionNumber.groovy** script in the **de.bund.bfr.knime.update.p2.deploy** project.

2. 