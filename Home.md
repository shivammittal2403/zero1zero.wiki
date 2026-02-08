Add-Type -AssemblyName System.Windows.Forms
Add-Type -AssemblyName System.Drawing

$endTime = (Get-Date).AddSeconds(90)

# Save original cursor position
$originalPos = [System.Windows.Forms.Cursor]::Position

function Random-MouseMove {
    $screen = [System.Windows.Forms.Screen]::PrimaryScreen.Bounds
    $x = Get-Random -Minimum 0 -Maximum $screen.Width
    $y = Get-Random -Minimum 0 -Maximum $screen.Height
    [System.Windows.Forms.Cursor]::Position = New-Object System.Drawing.Point($x,$y)
}

function Random-Flash {
    $form = New-Object Windows.Forms.Form
    $form.WindowState = "Maximized"
    $form.FormBorderStyle = "None"
    $form.TopMost = $true

    $color = [System.Drawing.Color]::FromArgb(
        (Get-Random -Minimum 50 -Maximum 255),
        (Get-Random -Minimum 50 -Maximum 255),
        (Get-Random -Minimum 50 -Maximum 255)
    )

    $form.BackColor = $color
    $form.Show()
    Start-Sleep -Milliseconds 200
    $form.Close()
}

function Random-Message {
    $messages = @(
        "System Integrity Compromised.",
        "Loading Quantum Interface...",
        "Desktop AI Activated.",
        "You have been selected.",
        "Error 0x9001: Reality Glitch."
    )
    $msg = Get-Random $messages
    [System.Windows.Forms.MessageBox]::Show($msg, "System Alert")
}

while ((Get-Date) -lt $endTime) {

    $choice = Get-Random -Minimum 1 -Maximum 5

    switch ($choice) {
        1 { Random-MouseMove }
        2 { Random-Flash }
        3 { Random-Message }
        4 { [console]::beep(800,200) }
    }

    Start-Sleep -Milliseconds 500
}

# Restore original mouse position
[System.Windows.Forms.Cursor]::Position = $originalPos

Write-Host "Prank completed. System restored."
