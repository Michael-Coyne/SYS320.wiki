$input = Read-Host "select services to view (please enter: all, running, stopped, or quit to end program ): "

if($input -eq 'all'){
    Get-Service
}elseif($input -eq 'running'){
    Get-Service | Where-Object {$_.Status -eq "Running"}
}elseif($input -eq 'stopped'){
    Get-Service | Where-Object {$_.Status -eq "Stopped"}
}elseif($input -eq 'quit'){
    break    
}else{
    Write-Host "invalid input!"
}
