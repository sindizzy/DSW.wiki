Notes on

# Open VS2010
# new project > Web>MVC 3 project... empty
# PM> Install-Package NuGet.Server
# built and tested on local workstation (pubish to a local directory on developers workstation)
#* added Network Service to read permissons
# created Packages directory in IIS, added dotspatial....nupkg
# nuget.ext list -s http://localhost/nuget/nugetserver/packages.svc/
http://localhost/nuget/nugetserver/packages.svc/

Install on River
# add WebDeployment to river
# create a packages virtual directory (d:\Packages_Nuget)
# Test
#* .\NuGetServer.deploy.cmd /T /M:river.sdsc.edu /U:valentin "/P:"
# Install
#* \NuGetServer.deploy.cmd /Y /M:river.sdsc.edu /U:valentin "/P:"
# set ASP.net on nuget to 4.0
# add Permission for NetworkService to Nuget

# http://stackoverflow.com/questions/451701/wcf-not-running-under-iis-6-0
