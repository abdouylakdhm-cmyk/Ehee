
$installerPath = Join-Path $env:TEMP "tailscale.msi"
$tsUrl = "https://pkgs.tailscale.com/stable/tailscale-1.82.0-amd64.msi"

Invoke-WebRequest -Uri $tsUrl -OutFile $installerPath

Start-Process msiexec.exe -ArgumentList "/i `"$installerPath`" /qn" -Wait
