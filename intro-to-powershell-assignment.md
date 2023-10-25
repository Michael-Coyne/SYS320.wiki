code from log.ps1 script 

$myDir = "C:\Users\User\Desktop"
Get-Eventlog -list 

$Log = Read-Host -Prompt "select a log to view"
$keyword = Read-Host -Prompt "select keyword to search for: "

Get-EventLog -LogName $Log -Newest 40 | where {$_.Message -ilike "*$keyword*"} | export-csv -NoTypeInfo `
-Path "$myDir\securitylogs.csv"


#Get-EventLog -LogName $Log -Newest 40 | export-csv -NoTypeInfo -Path "$myDir\securitylogs.csv"
