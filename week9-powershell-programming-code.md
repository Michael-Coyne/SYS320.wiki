$myDir = "C:\Users\User\Desktop"

ipconfig /all | Select-String "DHCP Server"
ipconfig /all | Select-String "DNS Server"

Get-Service | Where-Object {$_.Status -eq "Running"} | Out-File -FilePath "$myDir\runningservices.csv"
Get-Process | Out-File -FilePath "$myDir\runningprocesses.csv"

Start-Process -FilePath "C:\Windows\System32\calc.exe"
Stop-Process -Name calc -Confirm -PassThru