FROM ghcr.io/pterodactyl/yolks:debian_trixie

ENV DOTNET_CLI_TELEMETRY_OPTOUT=1 \
 DOTNET_SYSTEM_CONSOLE_ALLOW_ANSI_COLOR_REDIRECTION=1

RUN wget -O ms-prod.deb https://packages.microsoft.com/config/debian/13/packages-microsoft-prod.deb \
 && dpkg -i ms-prod.deb \
 && rm -f ms-prod.deb

RUN apt-get update \
 && apt-get install -y --no-install-recommends aspnetcore-runtime-10.0 \
 && apt-get clean \ 
 && rm -rf /var/lib/apt/lists/*

USER container
