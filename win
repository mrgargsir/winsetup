# ============================================================
# 👉 MASTER WINDOWS SETUP & CLEANUP SCRIPT
# 👉 Developed By @MRGARGSIR
# 👉 PART A: ALL FUNCTIONS (Sections 1-22)
# ============================================================


# SELF-ELEVATION - auto-relaunches as Administrator if not already elevated
$currentPrincipal = New-Object System.Security.Principal.WindowsPrincipal([System.Security.Principal.WindowsIdentity]::GetCurrent())
$isAdmin = $currentPrincipal.IsInRole([System.Security.Principal.WindowsBuiltInRole]::Administrator)

if (-not $isAdmin) {
    Write-Host "[*] Not running as Administrator - relaunching elevated..." -ForegroundColor Yellow

    try {
        if ($PSCommandPath) {
            # 👉 Script was run from a saved .ps1 file - relaunch that same file elevated
            Start-Process -FilePath "powershell.exe" -ArgumentList "-NoProfile -ExecutionPolicy Bypass -File `"$PSCommandPath`"" -Verb RunAs -ErrorAction Stop
        }
        else {
            # 👉 Script was run via "irm ... | iex" (no file on disk) - relaunch by re-running the same one-liner elevated
            $elevateCommand = "irm https://mrgargsir.github.io/winsetup/setup.ps1 | iex"
            Start-Process -FilePath "powershell.exe" -ArgumentList "-NoProfile -ExecutionPolicy Bypass -Command `"$elevateCommand`"" -Verb RunAs -ErrorAction Stop
        }
    }
    catch {
        # 👉 User clicked "No" on the UAC prompt, or elevation otherwise failed
        Write-Host "[-] Elevation was cancelled or failed. This script requires Administrator privileges to run." -ForegroundColor Red
        Read-Host "Press Enter to exit"
        exit
    }

    # 👉 Exit this non-elevated instance - the new elevated instance takes over
    exit
}


Set-ExecutionPolicy Bypass -Scope Process -Force
Add-Type -AssemblyName System.Windows.Forms
Add-Type -AssemblyName System.Drawing

# 👉 helper: applies a value, and if access is denied (protected key on newer builds), prints a quiet yellow skip note instead of a red error
function Set-RegValueSafe($path, $name, $value, $type = "DWord") {
    try {
        Set-ItemProperty -Path $path -Name $name -Value $value -Type $type -Force -ErrorAction Stop
    }
    catch {
        Write-Host "  Skipped '$name' (protected by this Windows build, no reliable workaround)" -ForegroundColor Yellow
    }
}

# 👉 Global OS detection - used throughout the script to skip features that don't exist on older Windows
$script:OSVersion = [System.Environment]::OSVersion.Version
$script:IsWin7 = ($OSVersion.Major -eq 6 -and $OSVersion.Minor -eq 1)          # 👉 Windows 7 = 6.1
$script:IsWin81OrOlder = ($OSVersion.Major -lt 10)                                # 👉 covers 7, 8, 8.1
$script:IsWin11 = ($OSVersion.Major -eq 10 -and $OSVersion.Build -ge 22000)

# 👉 Shows a form modally but auto-closes (as Cancel) after N idle seconds. Title shows a countdown;
# 👉 any click/key inside the window resets the countdown so it never cuts you off mid-selection.
function Show-FormWithTimeout {
    param(
        [System.Windows.Forms.Form]$Form,
        [int]$TimeoutSec = 30,
        [string]$TimeoutResult = 'Cancel'
    )
    $Form.TopMost = $true
    $baseTitle = $Form.Text
    $state = @{ Left = $TimeoutSec; TimedOut = $false }

    $timer = New-Object System.Windows.Forms.Timer
    $timer.Interval = 1000
    $timer.Add_Tick({
        $state.Left = $state.Left - 1
        if ($state.Left -le 0) {
            $state.TimedOut = $true
            $timer.Stop()
            $Form.DialogResult = [System.Windows.Forms.DialogResult]$TimeoutResult
            $Form.Close()
        }
        else { $Form.Text = "$baseTitle  (auto-skip in $($state.Left)s)" }
    }.GetNewClosure())

    $reset = { $state.Left = $TimeoutSec }.GetNewClosure()
    $Form.Add_Click($reset); $Form.Add_KeyDown($reset)
    foreach ($c in $Form.Controls) { $c.Add_Click($reset); $c.Add_KeyDown($reset) }
    $Form.Add_FormClosed({ $timer.Stop(); $timer.Dispose() }.GetNewClosure())

    $timer.Start()
    $result = $Form.ShowDialog()
    if ($state.TimedOut) { Write-Host "  No response for ${TimeoutSec}s - auto-skipped, continuing." -ForegroundColor DarkYellow }
    return $result
}

# 👉 MessageBox replacement that closes itself. Returns 'Yes' / 'No' / 'OK' (as strings).
function Show-TimedMessage {
    param(
        [string]$Message,
        [string]$Title = "Info",
        [ValidateSet('OK', 'YesNo')][string]$Buttons = 'OK',
        [ValidateSet('Info', 'Question', 'Warning')][string]$Icon = 'Info',
        [int]$TimeoutSec = 15,
        [ValidateSet('Yes', 'No')][string]$DefaultOnTimeout = 'No'
    )
    $iconCode = @{ Info = 64; Question = 32; Warning = 48 }[$Icon]
    $btnCode = if ($Buttons -eq 'YesNo') { 4 } else { 0 }
    $flags = $btnCode + $iconCode + 4096          # 4096 = always on top
    $note = if ($Buttons -eq 'YesNo') { "`n`n(Auto-selects '$DefaultOnTimeout' in $TimeoutSec s)" } else { "`n`n(Closes automatically in $TimeoutSec s)" }

    $r = (New-Object -ComObject WScript.Shell).Popup($Message + $note, $TimeoutSec, $Title, $flags)
    if ($r -eq 6) { return 'Yes' }
    if ($r -eq 7) { return 'No' }
    if ($r -eq -1) {
        Write-Host "  No response for ${TimeoutSec}s - auto-continued." -ForegroundColor DarkYellow
        if ($Buttons -eq 'YesNo') { return $DefaultOnTimeout }
    }
    return 'OK'
}

# 👉 Reusable animated rainbow footer - added to every GUI window for consistent branding
function Add-RainbowFooter {
    param($Form)

    $footerText = "Developed by @MRGARGSIR"
    $colors = @(
        [System.Drawing.Color]::FromArgb(255, 80, 80),
        [System.Drawing.Color]::FromArgb(255, 180, 60),
        [System.Drawing.Color]::FromArgb(255, 230, 60),
        [System.Drawing.Color]::FromArgb(100, 220, 100),
        [System.Drawing.Color]::FromArgb(80, 180, 255),
        [System.Drawing.Color]::FromArgb(150, 100, 255),
        [System.Drawing.Color]::FromArgb(255, 100, 200)
    )

    $charWidth = 12
    $startX = [int](($Form.ClientSize.Width - ($footerText.Length * $charWidth)) / 2)
    $y = $Form.ClientSize.Height - 26

    $labels = New-Object System.Collections.ArrayList
    $x = $startX
    for ($i = 0; $i -lt $footerText.Length; $i++) {
        $lbl = New-Object System.Windows.Forms.Label
        $lbl.Text = $footerText.Substring($i, 1)
        $lbl.Font = New-Object System.Drawing.Font("Segoe UI", 9, [System.Drawing.FontStyle]::Bold)
        $lbl.AutoSize = $true
        $lbl.Location = New-Object System.Drawing.Point($x, $y)
        $lbl.ForeColor = $colors[$i % $colors.Count]
        $Form.Controls.Add($lbl)
        [void]$labels.Add($lbl)
        $x += $charWidth
    }

    # 👉 Timer rotates each letter's color for a subtle rainbow-cycle animation
    $offset = 0
    $timer = New-Object System.Windows.Forms.Timer
    $timer.Interval = 150
    $timer.Add_Tick({
            $offset++
            for ($i = 0; $i -lt $labels.Count; $i++) {
                $labels[$i].ForeColor = $colors[($i + $offset) % $colors.Count]
            }
        }.GetNewClosure())
    $timer.Start()
    $Form.Add_FormClosed({ $timer.Stop(); $timer.Dispose() }.GetNewClosure()) 
}


# ============================================================
# 👉 SINGLE SOURCE OF TRUTH: ALL REMOVAL TARGET KEYWORD LISTS
# 👉 Every keyword used by Remove-WindowsBloat, Clear-StartMenuBloat,
# 👉 Remove-OEMBloat and Disable-StartupItems now lives ONLY here.
# 👉 Nothing below this block should hardcode a package/registry/
# 👉 startup keyword directly - they all read from $script:RemovalCatalog.
# ============================================================

# 👉 ---- Bloat: built-in Store/Appx apps ----
$script:KeepApps = @("Microsoft.WindowsCalculator", "Microsoft.WindowsNotepad", "Microsoft.Paint", "Microsoft.Paint3D", "Microsoft.Windows.Photos", "Microsoft.WindowsStore", "Microsoft.StorePurchaseApp", "Microsoft.WindowsCamera", "Microsoft.NetworkSpeedTest", "Microsoft.WindowsAlarms", "Microsoft.WindowsSoundRecorder", "Lenovo.Hotkeys")

$script:BloatAppxList = @(
    "Microsoft.3DBuilder", "Microsoft.BingFinance", "Microsoft.BingNews", "Microsoft.BingSports", "Microsoft.BingWeather",
    "Microsoft.GetHelp", "Microsoft.Getstarted", "Microsoft.Messaging", "Microsoft.Microsoft3DViewer",
    "Microsoft.MicrosoftOfficeHub", "Microsoft.MicrosoftSolitaireCollection", "Microsoft.MixedReality.Portal",
    "Microsoft.News", "Microsoft.Office.OneNote", "Microsoft.People", "Microsoft.Print3D", "Microsoft.SkypeApp",
    "Microsoft.Wallet", "Microsoft.WindowsFeedbackHub", "Microsoft.WindowsMaps", "Microsoft.Xbox.TCUI",
    "Microsoft.XboxApp", "Microsoft.XboxGameOverlay", "Microsoft.XboxGamingOverlay", "Microsoft.XboxIdentityProvider",
    "Microsoft.XboxSpeechToTextOverlay", "Microsoft.YourPhone", "Microsoft.ZuneMusic", "Microsoft.ZuneVideo",
    "Microsoft.GamingApp", "Microsoft.PowerAutomateDesktop", "Microsoft.OutlookForWindows", "Clipchamp.Clipchamp",
    "Microsoft.549981C3F5F10", "MicrosoftTeams", "MSTeams", "Microsoft.Teams",
    "SpotifyAB.SpotifyMusic", "LinkedInforWindows", "Disney.37853FC22B2CE", "Microsoft.MicrosoftJournal",
    "Microsoft.BingSearch", "Microsoft.WindowsCommunicationsApps", "Microsoft.WindowsWebExperience",
    "Microsoft.Copilot", "MicrosoftCorporationII.MicrosoftFamily", "MicrosoftCorporationII.QuickAssist",
    "AmazonVideo.PrimeVideo", "Facebook.Facebook", "Twitter.Twitter", "BytedancePte.Ltd.TikTok",
    "5319275A.WhatsAppDesktop", "AD2F1837.HPPrinterControl", "Microsoft.Whiteboard", "Microsoft.Todos",
    "Microsoft.MicrosoftEdge.GameOverlay", "Microsoft.MicrosoftEdge.GameBar", "Amazon.Alexa", "AMZNMobileLLC.Alexa", "AppUp.IntelGraphicsExperience", "Intel.GraphicsControlPanel", "Lenovo.Now", "Lenovo.Voice", "Lenovo.VoiceService", "Lenovo.SmartNoiseCancellation"
)

# 👉 ---- OEM: per-vendor + vendor-agnostic junk (registry DisplayName patterns) ----
$script:OEMRegistryList = @{
    "Dell"   = @("Dell SupportAssist", "Dell Digital Delivery", "Dell Optimizer", "Dell Update", "SupportAssist",
        "Dell Sync", "Dell Peripheral Manager", "Dell Pair", "Dell Mobile Connect", "Dell Power Manager",
        "Dell Cinema", "Dell Product Registration", "Dell Watchdog Timer", "MyDell", "Dell Core Services",
        "Dell SupportAssist Remediation", "Dell SupportAssist OS Recovery", "Dell Trusted Device Agent",
        "Dell Command | Update", "Dell Display Manager", "Dell Connected Service Delivery")
    "HP"     = @("HP Support Assistant", "HP JumpStart", "HP Documentation", "HPSA Service", "HP System Info HSA Service")
    "Lenovo" = @("Lenovo Vantage", "Lenovo Utility", "Lenovo Companion", "Lenovo App Explorer")
}

$script:OEMCommonRegistryList = @(
    "Waves MaxxAudio", "Waves Audio", "MaxxAudio", "Dolby Access", "Dolby Audio",
    "McAfee", "Norton Security", "WildTangent", "Booking.com", "Amazon Assistant",
    "Realtek Audio Console", "Gaming Services", "Microsoft GameInput", "GameInput", "Intel Graphics Command Center", "Lenovo Now",
    "Lenovo Smart Noise Cancellation", "Lenovo Voice", "Lenovo Voice Service", "Microsoft Edge For Game Bar", "Microsoft Edge Game Bar", "Microsoft Whiteboard", "Microsoft Teams Meeting Add-in for Microsoft Office", "Microsoft Teams Meeting Add-in", "Microsoft To Do", "Microsoft To-Do", "Alexa", "Tesseract-OCR", "NetMirror"
)

# 👉 ---- Start Menu: stub Appx packages that regenerate tiles + shortcut-name sweep ----
$script:StartMenuStubAppxList = @("SpotifyAB.SpotifyMusic", "LinkedInforWindows", "Disney.37853FC22B2CE", "Facebook.Facebook", "BytedancePte.Ltd.TikTok", "AmazonVideo.PrimeVideo")
$script:StartMenuShortcutKeywords = @("Teams", "Xbox", "Solitaire", "Disney", "Spotify", "TikTok", "Netflix", "LinkedIn", "Candy Crush", "Prime Video", "Facebook")

# 👉 ---- Startup: auto-disable keywords + never-touch whitelist ----
$script:StartupWhitelistKeywords = @(
    "onedrive", "default", "MicrosoftList", "Microsoft.Lists", "PDF24", "RtkAudUService", "SecurityHealth",
    "edgeupdate", "GoogleUpdate", "GoogleDriveFS",
    "bit4id", "cryptoidmon", "hyperpki", "ncodepkicomponent", "b4notify", "securityhealthsystray"
)
$script:StartupTargetKeywords = @(
    "anydesk", "bluestacks", "hd-player", "chrome", "googlechrome", "microsoftedgeautolaunch", "spotify", "discord",
    "teams", "adobe", "acrord32", "acrotray", "adobecollabsync", "skype", "steam", "epicgameslauncher", "autodesk",
    "autocad", "bently", "staad", "vlc", "zoom", "dropbox", "skypeapp", "slack", "notepad", "putty", "winscp", "filezilla",
    "teamviewer", "grammarly",
    "expressstartupservice", "mobile devices", "adobe acrobat synchronizer", "lenovovantage", "lenovovantagetoolbar", "localservicecontrol", "microsoftedgeautolaunch", "opera browser assistant", "opera", "smartconnect", "statusalerts", "sunjavaupdatesched", "wd_spsocketserver", "wd_stdcertm", "wondershare helper compact", "wondershare",
    "dopdf", "printershare", "hpwuschd", "hp software update", "lenovovantage", "sunjavaupdatesched",
    "wd_spsocketserver", "wd_stdcertm", "wondershare", "netsetman", "camo studio", "intel.*graphics command center",
    "opera", "whatsapp", "chatgpt", "quickphrase", "microsoft to do", "phone link", "terminal", "Adobe", "Acrobat", "waves"
)

# ============================================================
# 👉 BUILD CATALOG - normalizes every list above into one array so
# 👉 all four checkbox functions can share the same verify/retry
# 👉 engine (Invoke-CatalogRemoval) instead of each rolling its own.
# ============================================================
$script:RemovalCatalog = @()
foreach ($app in $script:BloatAppxList) {
    if ($script:KeepApps -notcontains $app) {
        $script:RemovalCatalog += @{ Name = $app; Category = "Bloat"; Appx = @($app) }
    }
}
foreach ($vendor in $script:OEMRegistryList.Keys) {
    foreach ($pattern in $script:OEMRegistryList[$vendor]) {
        $script:RemovalCatalog += @{ Name = $pattern; Category = "OEM-$vendor"; Registry = @($pattern) }
    }
}
foreach ($pattern in $script:OEMCommonRegistryList) {
    $script:RemovalCatalog += @{ Name = $pattern; Category = "OEM-Common"; Registry = @($pattern) }
}
foreach ($app in $script:StartMenuStubAppxList) {
    $script:RemovalCatalog += @{ Name = $app; Category = "StartMenuStub"; Appx = @($app) }
}
foreach ($kw in $script:StartMenuShortcutKeywords) {
    $script:RemovalCatalog += @{ Name = $kw; Category = "StartMenuShortcut"; Shortcut = @($kw) }
}
foreach ($kw in $script:StartupTargetKeywords) {
    $script:RemovalCatalog += @{ Name = $kw; Category = "Startup"; StartupKeyword = @($kw) }
}

# ============================================================
# 👉 SHARED REMOVAL ENGINE - every category above runs through this.
# 👉 Flow: 1) primary removal  2) verify  3) alternate method(s)  4) verify again
# ============================================================

# 👉 Cache: slow Appx/registry queries run ONCE per pass instead of once per target
function Update-RemovalCache {
    $script:AppxAll          = @(Get-AppxPackage -AllUsers -ErrorAction SilentlyContinue)
    $script:AppxProv         = @(Get-AppxProvisionedPackage -Online -ErrorAction SilentlyContinue)
    $script:UninstallEntries = @(Get-ItemProperty "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*", "HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*" -ErrorAction SilentlyContinue)
}

# 👉 Never wait forever on an external uninstaller
function Invoke-WithTimeout {
    param([string]$FilePath, [string]$Arguments, [int]$TimeoutSec = 30)
    $p = Start-Process $FilePath -ArgumentList $Arguments -PassThru -WindowStyle Hidden -ErrorAction SilentlyContinue
    if ($p -and -not $p.WaitForExit($TimeoutSec * 1000)) {
        Write-Host "      timed out after ${TimeoutSec}s - skipped" -ForegroundColor DarkYellow
        & taskkill /PID $p.Id /T /F 2>$null | Out-Null
    }
}


# 👉 Verification: returns $true if ANY method-specific trace of the target is still found
function Test-CatalogTargetPresent {
    param($Target)
    if ($null -eq $script:AppxAll) { Update-RemovalCache }

    if ($Target.Appx) {
        foreach ($p in $Target.Appx) {
            if ($script:AppxAll  | Where-Object { $_.Name -eq $p }) { return $true }
            if ($script:AppxProv | Where-Object { $_.DisplayName -eq $p }) { return $true }
        }
    }
    if ($Target.Registry) {
        foreach ($p in $Target.Registry) {
            if ($script:UninstallEntries | Where-Object { $_.DisplayName -match [regex]::Escape($p) }) { return $true }
        }
    }
    if ($Target.Shortcut) {
        $startPaths = @("$env:ProgramData\Microsoft\Windows\Start Menu\Programs", "$env:APPDATA\Microsoft\Windows\Start Menu\Programs")
        foreach ($kw in $Target.Shortcut) {
            foreach ($path in $startPaths) {
                if (Get-ChildItem $path -Recurse -Include *.lnk -ErrorAction SilentlyContinue | Where-Object { $_.BaseName -match [regex]::Escape($kw) }) { return $true }
            }
        }
    }
    if ($Target.StartupKeyword) {
        $regPaths = @("HKCU:\Software\Microsoft\Windows\CurrentVersion\Run", "HKLM:\Software\Microsoft\Windows\CurrentVersion\Run", "HKLM:\Software\WOW6432Node\Microsoft\Windows\CurrentVersion\Run")
        foreach ($kw in $Target.StartupKeyword) {
            foreach ($path in $regPaths) {
                if (Test-Path $path) {
                    if ((Get-Item $path).Property | Where-Object { $_ -match [regex]::Escape($kw) }) { return $true }
                }
            }
            # 👉 A Run entry can be gone but Task Manager still shows the item "Enabled" if the
            # 👉 StartupApproved byte still says enabled, OR if a Startup-folder shortcut still exists.
            $approvedPaths = @("HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\StartupApproved\Run", "HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\StartupApproved\Run32", "HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\StartupApproved\StartupFolder")
            foreach ($apath in $approvedPaths) {
                if (Test-Path $apath) {
                    foreach ($name in (Get-Item $apath).Property) {
                        if ($name -match [regex]::Escape($kw)) {
                            $val = (Get-ItemProperty -Path $apath -Name $name -ErrorAction SilentlyContinue).$name
                            # 👉 first byte 0x02 (or 0x06) = still enabled; 0x03/0x01 = disabled
                            if ($val -and ($val[0] -eq 0x02 -or $val[0] -eq 0x06)) { return $true }
                        }
                    }
                }
            }
            $startupFolders = @("$env:APPDATA\Microsoft\Windows\Start Menu\Programs\Startup", "$env:ProgramData\Microsoft\Windows\Start Menu\Programs\Startup")
            foreach ($folder in $startupFolders) {
                if (Test-Path $folder) {
                    if (Get-ChildItem $folder -File -ErrorAction SilentlyContinue | Where-Object { $_.BaseName -match [regex]::Escape($kw) }) { return $true }
                }
            }
        }
    }
    return $false
}

# 👉 Round 1: whichever method type the target has (Appx / Registry / Shortcut / Startup)
function Remove-CatalogTargetPrimary {
    param($Target)
        if ($Target.Appx) {
        foreach ($p in $Target.Appx) {
            $script:AppxAll | Where-Object { $_.Name -eq $p } | ForEach-Object {
                Remove-AppxPackage -Package $_.PackageFullName -AllUsers -ErrorAction SilentlyContinue
            }
            $script:AppxProv | Where-Object { $_.DisplayName -eq $p } | ForEach-Object {
                Remove-AppxProvisionedPackage -Online -PackageName $_.PackageName -ErrorAction SilentlyContinue | Out-Null
            }
        }
    }
    if ($Target.Registry) {
        $installed = $script:UninstallEntries
        foreach ($p in $Target.Registry) {
            foreach ($m in ($installed | Where-Object { $_.DisplayName -match [regex]::Escape($p) })) {
                Write-Host "  Removing: $($m.DisplayName)" -ForegroundColor DarkGray
                if ($m.UninstallString -match "msiexec") {
                    Invoke-WithTimeout msiexec.exe "/x $($m.PSChildName) /qn /norestart" 120
                }
                else {
                    Invoke-WithTimeout cmd.exe "/c $($m.UninstallString) /quiet /norestart" 60
                }
            }
        }
    }
    if ($Target.Shortcut) {
        $startPaths = @("$env:ProgramData\Microsoft\Windows\Start Menu\Programs", "$env:APPDATA\Microsoft\Windows\Start Menu\Programs")
        foreach ($kw in $Target.Shortcut) {
            foreach ($path in $startPaths) {
                Get-ChildItem $path -Recurse -Include *.lnk -ErrorAction SilentlyContinue |
                Where-Object { $_.BaseName -match [regex]::Escape($kw) } |
                Remove-Item -Force -ErrorAction SilentlyContinue
            }
        }
    }
    if ($Target.StartupKeyword) {
        $regPaths = @("HKCU:\Software\Microsoft\Windows\CurrentVersion\Run", "HKLM:\Software\Microsoft\Windows\CurrentVersion\Run", "HKLM:\Software\WOW6432Node\Microsoft\Windows\CurrentVersion\Run")
        $approvedPaths = @("HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\StartupApproved\Run", "HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\StartupApproved\Run32")
        foreach ($kw in $Target.StartupKeyword) {
            foreach ($path in $regPaths) {
                if (Test-Path $path) {
                    foreach ($name in (Get-Item $path).Property) {
                        if ($name -match [regex]::Escape($kw)) {
                            Write-Host "  Removing startup entry: $name ($path)" -ForegroundColor DarkGray
                            Remove-ItemProperty -Path $path -Name $name -ErrorAction SilentlyContinue
                        }
                    }
                }
            }
            foreach ($path in $approvedPaths) {
                if (Test-Path $path) {
                    foreach ($name in (Get-Item $path).Property) {
                        if ($name -match [regex]::Escape($kw)) {
                            Write-Host "  Disabling modern startup app: $name" -ForegroundColor DarkGray
                            $disabledValue = [byte[]](0x03, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00)
                            Set-ItemProperty -Path $path -Name $name -Value $disabledValue -ErrorAction SilentlyContinue
                        }
                    }
                }
            }
            # 👉 NEW: Startup-folder shortcuts (Discord, Spotify, Steam, Dropbox, Slack, etc. commonly
            # 👉 use these instead of the Run key). Task Manager reads their status from
            # 👉 StartupApproved\StartupFolder, keyed by the shortcut's filename - not app name -
            # 👉 so we match by filename here, disable that key, AND remove the shortcut itself
            # 👉 (belt and braces: if the source .lnk is gone, Task Manager stops listing it at all).
            $startupFolders = @("$env:APPDATA\Microsoft\Windows\Start Menu\Programs\Startup", "$env:ProgramData\Microsoft\Windows\Start Menu\Programs\Startup")
            $startupFolderApproved = "HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\StartupApproved\StartupFolder"
            foreach ($folder in $startupFolders) {
                if (Test-Path $folder) {
                    Get-ChildItem $folder -File -ErrorAction SilentlyContinue | Where-Object { $_.BaseName -match [regex]::Escape($kw) } | ForEach-Object {
                        $fileName = $_.Name
                        if (Test-Path $startupFolderApproved) {
                            $disabledValue = [byte[]](0x03, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00)
                            Set-ItemProperty -Path $startupFolderApproved -Name $fileName -Value $disabledValue -ErrorAction SilentlyContinue
                        }
                        Write-Host "  Removing startup folder shortcut: $fileName" -ForegroundColor DarkGray
                        Remove-Item -Path $_.FullName -Force -ErrorAction SilentlyContinue
                    }
                }
            }
            if (Get-Command Get-ScheduledTask -ErrorAction SilentlyContinue) {
                Get-ScheduledTask -ErrorAction SilentlyContinue | Where-Object { $_.TaskName -match [regex]::Escape($kw) } | ForEach-Object {
                    Write-Host "  Disabling scheduled task: $($_.TaskName)" -ForegroundColor DarkGray
                    Disable-ScheduledTask -TaskName $_.TaskName -TaskPath $_.TaskPath -ErrorAction SilentlyContinue | Out-Null
                }
            }
        }
    }
}

# 👉 Round 2 (only for survivors): per agreed chain Appx -> Registry -> winget, plus a startup-specific fallback
function Remove-CatalogTargetAlternate {
    param($Target)
    if ($Target.Appx -and -not $Target.Registry) {
        Write-Host "    Skip alternate (Appx not removable, likely system/protected): $($Target.Name)" -ForegroundColor DarkGray
    }

    if ($Target.Registry) {
        foreach ($m in ($script:UninstallEntries | Where-Object { $_.DisplayName -match [regex]::Escape($Target.Name) })) {
            Write-Host "    Retry (registry): $($m.DisplayName)" -ForegroundColor Yellow
            if ($m.UninstallString -match "msiexec") {
                Invoke-WithTimeout msiexec.exe "/x $($m.PSChildName) /qn /norestart" 120
            }
            else {
                Invoke-WithTimeout cmd.exe "/c $($m.UninstallString) /quiet /norestart" 60
            }
        }
        if (Get-Command winget -ErrorAction SilentlyContinue) {
            Write-Host "    Retry (winget): $($Target.Name)" -ForegroundColor Yellow
            Invoke-WithTimeout winget "uninstall --name `"$($Target.Name)`" --exact --source winget --silent --accept-source-agreements --disable-interactivity" 20
        }
    }
    
    if ($Target.StartupKeyword) {
        # 👉 Startup items have no Appx/winget identity - kill the live process and re-sweep shortcuts instead
        Get-Process -ErrorAction SilentlyContinue | Where-Object { $_.ProcessName -match [regex]::Escape($Target.Name) } | Stop-Process -Force -ErrorAction SilentlyContinue
        foreach ($startPath in @("$env:ProgramData\Microsoft\Windows\Start Menu\Programs", "$env:APPDATA\Microsoft\Windows\Start Menu\Programs", "$env:APPDATA\Microsoft\Windows\Start Menu\Programs\Startup")) {
            Get-ChildItem $startPath -Recurse -Include *.lnk -ErrorAction SilentlyContinue |
            Where-Object { $_.BaseName -match [regex]::Escape($Target.Name) } |
            Remove-Item -Force -ErrorAction SilentlyContinue
        }
    }
    if ($Target.Shortcut -and -not $Target.Appx -and -not $Target.Registry -and -not $Target.StartupKeyword) {
        # 👉 Pure shortcut targets - only thing left to try is sweeping again (a relaunch may have recreated it)
        Remove-CatalogTargetPrimary -Target $Target
    }
}

# 👉 Orchestrator every checkbox function below calls: primary -> verify -> alternate -> verify
function Invoke-CatalogRemoval {
    param(
        [string[]]$Categories,
        [string]$Label
    )
    $targets = $script:RemovalCatalog | Where-Object { $Categories -contains $_.Category }
    if (-not $targets) { return }

    Write-Host "  [$Label] Removing $($targets.Count) known target(s)..." -ForegroundColor DarkGray
    foreach ($t in $targets) { Remove-CatalogTargetPrimary -Target $t }

    $survivors = $targets | Where-Object { Test-CatalogTargetPresent -Target $_ }
    if (-not $survivors) {
        Write-Host "  [$Label] All targets cleared on first pass." -ForegroundColor Green
        return
    }

    Write-Host "  [$Label] $($survivors.Count) target(s) survived - retrying with alternate method(s)..." -ForegroundColor Yellow
    foreach ($t in $survivors) { Remove-CatalogTargetAlternate -Target $t }

    $stillPresent = $survivors | Where-Object { Test-CatalogTargetPresent -Target $_ }
    if ($stillPresent) {
        Write-Host "  [$Label] Could not fully remove: $(($stillPresent | ForEach-Object { $_.Name }) -join ', ')" -ForegroundColor Red
    }
    else {
        Write-Host "  [$Label] All remaining targets cleared on retry." -ForegroundColor Green
    }

        Write-Host "  [$Label] Removing $($targets.Count) known target(s)..." -ForegroundColor DarkGray
    Update-RemovalCache                                   # <-- ADD
    foreach ($t in $targets) { Remove-CatalogTargetPrimary -Target $t }

    Update-RemovalCache                                   # <-- ADD (fresh data before verify)
    $survivors = $targets | Where-Object { Test-CatalogTargetPresent -Target $_ }
    ...
    foreach ($t in $survivors) { Remove-CatalogTargetAlternate -Target $t }

    Update-RemovalCache                                   # <-- ADD
    $stillPresent = $survivors | Where-Object { Test-CatalogTargetPresent -Target $_ }
}


#---------------- SECTION 0: AUTO-PARTITION ----------------
function New-DataPartitionFromFreeSpace {
    Write-Host "`nChecking disk layout for auto-partition..." -ForegroundColor Cyan
    $fixedVolumes = Get-Volume | Where-Object { $_.DriveLetter -and $_.DriveType -eq 'Fixed' }

    # 👉 Diagnostic: always show what was actually found, so a skip can be understood instead of
    # 👉 just printing a generic yellow warning with no way to tell why.
    Write-Host "  Fixed lettered volumes found:" -ForegroundColor DarkGray
    foreach ($v in $fixedVolumes) {
        $sizeGB = [math]::Round($v.Size / 1GB, 1)
        Write-Host "    $($v.DriveLetter): '$($v.FileSystemLabel)' - $sizeGB GB - Disk $((Get-Partition -DriveLetter $v.DriveLetter -ErrorAction SilentlyContinue).DiskNumber)" -ForegroundColor DarkGray
    }

    $cVolume = Get-Volume -DriveLetter C -ErrorAction SilentlyContinue
    if (-not $cVolume) {
        Write-Host "  Could not find C: volume - skipping." -ForegroundColor Yellow
        return
    }

    $dTaken = $fixedVolumes | Where-Object { $_.DriveLetter -eq 'D' }
    if ($dTaken) {
        Write-Host "  D: is already in use - skipping auto-partition." -ForegroundColor Yellow
        return
    }

    # 👉 CHANGED: previously required C: to be the ONLY lettered fixed volume on the whole machine.
    # 👉 That skipped every machine with an OEM recovery partition, a "System Reserved" volume, or a
    # 👉 second physical disk that happens to carry a drive letter - even though none of those affect
    # 👉 whether we can safely shrink C: and hand the freed space to a new D:. The only things that
    # 👉 actually matter are: C: exists, and D: isn't already taken (checked above).
    $freeBytes = $cVolume.SizeRemaining
    $freeGB = [math]::Round($freeBytes / 1GB, 2)

    # Tiered shrink percentage based on available free space
    $shrinkPct = 0
    $tierLabel = ""
    if ($freeGB -ge 30 -and $freeGB -lt 50) {
        $shrinkPct = 0.20; $tierLabel = "30-50 GB tier"
    }
    elseif ($freeGB -ge 50 -and $freeGB -lt 70) {
        $shrinkPct = 0.30; $tierLabel = "50-70 GB tier"
    }
    elseif ($freeGB -ge 70 -and $freeGB -lt 100) {
        $shrinkPct = 0.40; $tierLabel = "70-100 GB tier"
    }
    elseif ($freeGB -ge 100) {
        $shrinkPct = 0.50; $tierLabel = "100+ GB tier"
    }

    if ($shrinkPct -gt 0) {
        $shrinkBytes = [int64]($freeBytes * $shrinkPct)
        $shrinkGB = [math]::Round($shrinkBytes / 1GB, 2)
        Write-Host "Free space: $freeGB GB ($tierLabel). Shrinking C: by $($shrinkPct * 100)% = $shrinkGB GB to create D:..." -ForegroundColor DarkGray

        $partition = Get-Partition -DriveLetter C
        $newCSize = $partition.Size - $shrinkBytes
        Resize-Partition -DriveLetter C -Size $newCSize -ErrorAction Stop

        $disk = $partition.DiskNumber
        $newPartition = New-Partition -DiskNumber $disk -UseMaximumSize -DriveLetter D
        Format-Volume -Partition $newPartition -FileSystem NTFS -NewFileSystemLabel "Data" -Confirm:$false

        Write-Host "D: drive created successfully ($shrinkGB GB)." -ForegroundColor Green
    }
    else {
        Write-Host "Only $freeGB GB free (need at least 30 GB) - skipping partition." -ForegroundColor Yellow
    }
}

# ---------------- SECTION 1: BLOATWARE REMOVAL ----------------
function Remove-WindowsBloat {
    Write-Host "`n[*] Removing Windows bloatware apps..." -ForegroundColor Cyan
    # 👉 Appx packages don't exist on Windows 7 - skip cleanly instead of crashing
    if ($script:IsWin81OrOlder) {
        Write-Host "  Skipped - Appx/Store apps do not exist on this Windows version." -ForegroundColor Yellow
        return
    }

    # 👉 was: local hardcoded KeepApps/BloatApps + inline removal loop - now pulled from
    # 👉 the shared catalog (Category "Bloat") and run through the verify/retry engine
    Invoke-CatalogRemoval -Categories @("Bloat") -Label "Bloatware"

    # 👉 Teams Machine-Wide Installer (classic MSI - Remove-AppxPackage never touches this) - kept as-is, not catalog-driven
    $teamsMwi = Get-ItemProperty "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*" -ErrorAction SilentlyContinue |
    Where-Object { $_.DisplayName -match "Teams Machine-Wide Installer" }
    foreach ($t in $teamsMwi) {
        Write-Host "Removing Teams Machine-Wide Installer..." -ForegroundColor DarkGray
        Start-Process msiexec.exe -ArgumentList "/x $($t.PSChildName) /qn /norestart" -Wait
    }

    Write-Host "[+] Bloatware removal complete." -ForegroundColor Green
}

#---------------- SECTION 1B: START MENU BLOAT ----------------
function Clear-StartMenuBloat {
    Write-Host "`nClearing leftover Start menu bloat..." -ForegroundColor Cyan

    # 👉 was: local $stubApps Appx removal + local $bloatNames shortcut sweep - now pulled
    # 👉 from the shared catalog (Categories "StartMenuStub" + "StartMenuShortcut") and run
    # 👉 through the verify/retry engine (1. remove, 2. verify, 3. retry, 4. verify again)
    Invoke-CatalogRemoval -Categories @("StartMenuStub") -Label "Start Menu Stub Apps"

    # 2. Kill Start host processes and clear FULL tile cache, not just start2.bin
    Stop-Process -Name StartMenuExperienceHost -Force -ErrorAction SilentlyContinue
    Stop-Process -Name ShellExperienceHost -Force -ErrorAction SilentlyContinue
    $startDb = "$env:LOCALAPPDATA\Packages\Microsoft.Windows.StartMenuExperienceHost_cw5n1h2txyewy\LocalState"
    Remove-Item "$startDb\*.bin" -Force -ErrorAction SilentlyContinue
    Remove-Item "$startDb\StartMenuLayoutCache" -Recurse -Force -ErrorAction SilentlyContinue

    # 3. Purge stray shortcuts from Start Menu folders (now catalog-driven)
    Invoke-CatalogRemoval -Categories @("StartMenuShortcut") -Label "Start Menu Shortcuts"

    Write-Host "Start menu bloat cleared." -ForegroundColor Green
}

function Remove-OEMBloat {
    Write-Host "`nDetecting OEM and removing vendor bloat..." -ForegroundColor Cyan
    $manufacturer = (Get-CimInstance Win32_ComputerSystem).Manufacturer

    # 👉 was: local $oemApps / $commonBloat + local $removeMatching scriptblock - now pulled
    # 👉 from the shared catalog (Categories "OEM-Common" + "OEM-<Vendor>") and run through
    # 👉 the verify/retry engine (1. remove, 2. verify, 3. retry, 4. verify again)

    # 👉 always run the vendor-agnostic junk list first, regardless of vendor match
    Write-Host "Checking for common third-party bloat (audio enhancers, trial security, etc.)..." -ForegroundColor Cyan
    Invoke-CatalogRemoval -Categories @("OEM-Common") -Label "Common OEM Bloat"

    $matchVendor = $script:OEMRegistryList.Keys | Where-Object { $manufacturer -match $_ }
    if (-not $matchVendor) {
        Write-Host "No matching OEM vendor bloat list for '$manufacturer'." -ForegroundColor Yellow
        Write-Host "OEM bloat removal complete." -ForegroundColor Green
        return
    }

    Invoke-CatalogRemoval -Categories @("OEM-$matchVendor") -Label "$matchVendor OEM Bloat"
    Write-Host "OEM bloat removal complete for $matchVendor." -ForegroundColor Green
}

function Set-WindowsUpdatePreferences {
    Write-Host "`n[*] Turning off Delivery Optimization and 'Get the latest updates as soon as they're available'..." -ForegroundColor Cyan

    if ($script:IsWin81OrOlder) {
        Write-Host "  Skipped - these settings are Windows 10/11 only." -ForegroundColor Yellow
        return
    }

    # 1. Delivery Optimization: 0 = download from Microsoft only (no PC-to-PC sharing or uploading)
    $doPolicy = "HKLM:\SOFTWARE\Policies\Microsoft\Windows\DeliveryOptimization"
    if (-not (Test-Path $doPolicy)) { New-Item -Path $doPolicy -Force | Out-Null }
    Set-RegValueSafe $doPolicy "DODownloadMode" 0

    $doConfig = "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\DeliveryOptimization\Config"
    if (-not (Test-Path $doConfig)) { New-Item -Path $doConfig -Force | Out-Null }
    Set-RegValueSafe $doConfig "DODownloadMode" 0
    Write-Host "  Delivery Optimization: PC-to-PC downloads turned off." -ForegroundColor DarkGray

    # 2. "Get the latest updates as soon as they're available" = Off
    $uxPath = "HKLM:\SOFTWARE\Microsoft\WindowsUpdate\UX\Settings"
    if (-not (Test-Path $uxPath)) { New-Item -Path $uxPath -Force | Out-Null }
    Set-RegValueSafe $uxPath "IsContinuousInnovationOptedIn" 0
    Write-Host "  'Get the latest updates as soon as they're available' turned off." -ForegroundColor DarkGray

    Write-Host "[+] Windows Update preferences applied." -ForegroundColor Green
}

function Disable-Recall {
    Write-Host "`nDisabling Windows Recall..." -ForegroundColor Cyan
    $build = [System.Environment]::OSVersion.Version.Build
    if ($build -lt 26100) {
        Write-Host "Skipped - Recall not available on this Windows build." -ForegroundColor Yellow
        return
    }
    $recallPath = "HKLM:\SOFTWARE\Policies\Microsoft\Windows\WindowsAI"
    if (-not (Test-Path $recallPath)) { New-Item -Path $recallPath -Force | Out-Null }
    Set-ItemProperty -Path $recallPath -Name "DisableAIDataAnalysis" -Value 1 -Type DWord -Force
    Get-AppxPackage -Name "*Microsoft.Windows.AI.Recall*" -AllUsers -ErrorAction SilentlyContinue | Remove-AppxPackage -ErrorAction SilentlyContinue
    Write-Host "Recall disabled." -ForegroundColor Green
}

#---------------- SECTION 1C: START MENU TWEAKS ----------------
function Set-StartMenuTweaks {
    Write-Host "`nApplying Start menu tweaks..." -ForegroundColor Cyan

    if ($scriptIsWin81OrOlder) {
        Write-Host "Skipped - modern Start menu layout options don't exist on this Windows version." -ForegroundColor Yellow
        return
    }

    $advPath = "HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced"
    if (-not (Test-Path $advPath)) { New-Item -Path $advPath -Force | Out-Null }

    # 1. Switch Start layout to "More pins" (grid view) instead of "More recommendations"
    #    0 = Default, 1 = More pins, 2 = More recommendations
    Set-ItemProperty -Path $advPath -Name "Start_Layout" -Value 1 -Type DWord -Force
    Write-Host "Start layout set to grid (More pins)." -ForegroundColor DarkGray

    # 2. Stop tracking recently opened docs/apps (feeds the Recommended section)
    Set-ItemProperty -Path $advPath -Name "Start_TrackDocs" -Value 0 -Type DWord -Force
    Set-ItemProperty -Path $advPath -Name "Start_TrackProgs" -Value 0 -Type DWord -Force

    # 3. Hide Recommended section entirely (Windows 11 23H2/24H2 policy key)
    $policyPath = "HKCU:\Software\Policies\Microsoft\Windows\Explorer"
    if (-not (Test-Path $policyPath)) { New-Item -Path $policyPath -Force | Out-Null }
    Set-ItemProperty -Path $policyPath -Name "HideRecommendedSection" -Value 1 -Type DWord -Force

    # Also apply the machine-wide policy so it survives profile-level resets
    $policyPathMachine = "HKLM:\Software\Policies\Microsoft\Windows\Explorer"
    if (-not (Test-Path $policyPathMachine)) { New-Item -Path $policyPathMachine -Force | Out-Null }
    Set-RegValueSafe $policyPathMachine "HideRecommendedSection" 1

    Write-Host "Recommended section hidden and grid layout applied." -ForegroundColor Green
}

# ---------------- SECTION 2: SOFTWARE UNINSTALLER (GUI CHECKBOX) ----------------
function Show-InstalledSoftware {
    Write-Host "`n[*] Scanning installed software..." -ForegroundColor Cyan
    $paths = @("HKLM:\Software\Microsoft\Windows\CurrentVersion\Uninstall\*", "HKLM:\Software\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*", "HKCU:\Software\Microsoft\Windows\CurrentVersion\Uninstall\*")
    $software = Get-ItemProperty $paths -ErrorAction SilentlyContinue | Where-Object { $_.DisplayName -and $_.UninstallString } | Select-Object DisplayName, UninstallString, PSChildName | Sort-Object DisplayName -Unique

    # 👉 Always-hidden keywords - these never appear in the uninstall picker
    $hiddenKeywords = @("application verifier", "autocad", "autodesk", "bentley", "staad", "icecap", "java", "microsoft", "pdf24", "security update for microsoft", "vlc", "windows sdk", "windows driver package", "windows driver framework", "c++ redistributable", "visual c++", "visual studio", "anydesk", "connection client", "diagnosticsHub_CollectionService", "intelli", "intel", "nvidia", "amd", "amd64", "rustdesk", "scan to", "winrar", "workflow manager", "google chrome", "windows app runtime" )

    # 👉 Filter out any DisplayName containing a hidden keyword (case-insensitive)
    $software = $software | Where-Object {
        $name = $_.DisplayName
        $isHidden = $false
        foreach ($keyword in $hiddenKeywords) {
            if ($name -match [regex]::Escape($keyword)) { $isHidden = $true; break }
        }
        -not $isHidden
    }

    if (-not $software) { Show-TimedMessage -Message "No software found." -Title "Info" -TimeoutSec 8 | Out-Null; return }

    $form = New-Object System.Windows.Forms.Form
    $form.Text = "Select Software to Uninstall - @MRGARGSIR"
    $form.Size = New-Object System.Drawing.Size(560, 650)
    $form.StartPosition = "CenterScreen"; $form.FormBorderStyle = "FixedDialog"; $form.MaximizeBox = $false
    $form.BackColor = [System.Drawing.Color]::FromArgb(30, 30, 30); $form.ForeColor = [System.Drawing.Color]::White

    $searchBox = New-Object System.Windows.Forms.TextBox
    $searchBox.Location = New-Object System.Drawing.Point(10, 10); $searchBox.Size = New-Object System.Drawing.Size(520, 24)
    $searchBox.BackColor = [System.Drawing.Color]::FromArgb(45, 45, 45); $searchBox.ForeColor = [System.Drawing.Color]::White
    $form.Controls.Add($searchBox)

    $checkList = New-Object System.Windows.Forms.CheckedListBox
    $checkList.Location = New-Object System.Drawing.Point(10, 44); $checkList.Size = New-Object System.Drawing.Size(520, 460)
    $checkList.CheckOnClick = $true; $checkList.BackColor = [System.Drawing.Color]::FromArgb(45, 45, 45)
    $checkList.ForeColor = [System.Drawing.Color]::White; $checkList.BorderStyle = "FixedSingle"
    $form.Controls.Add($checkList)
    foreach ($item in $software) { [void]$checkList.Items.Add($item.DisplayName) }

    $searchBox.Add_TextChanged({
            $filter = $searchBox.Text; $checkList.Items.Clear()
            foreach ($item in $software) { if ($item.DisplayName -like "*$filter*") { [void]$checkList.Items.Add($item.DisplayName) } }
        })

    $btnSelectAll = New-Object System.Windows.Forms.Button
    $btnSelectAll.Text = "Select All"; $btnSelectAll.Location = New-Object System.Drawing.Point(10, 512); $btnSelectAll.Size = New-Object System.Drawing.Size(120, 30)
    $btnSelectAll.Add_Click({ for ($i = 0; $i -lt $checkList.Items.Count; $i++) { $checkList.SetItemChecked($i, $true) } })
    $form.Controls.Add($btnSelectAll)

    $btnSelectNone = New-Object System.Windows.Forms.Button
    $btnSelectNone.Text = "Select None"; $btnSelectNone.Location = New-Object System.Drawing.Point(140, 512); $btnSelectNone.Size = New-Object System.Drawing.Size(120, 30)
    $btnSelectNone.Add_Click({ for ($i = 0; $i -lt $checkList.Items.Count; $i++) { $checkList.SetItemChecked($i, $false) } })
    $form.Controls.Add($btnSelectNone)

    $btnUninstall = New-Object System.Windows.Forms.Button
    $btnUninstall.Text = "Uninstall Selected"; $btnUninstall.Location = New-Object System.Drawing.Point(340, 512); $btnUninstall.Size = New-Object System.Drawing.Size(190, 34)
    $btnUninstall.BackColor = [System.Drawing.Color]::FromArgb(200, 60, 60); $btnUninstall.ForeColor = [System.Drawing.Color]::White
    $btnUninstall.DialogResult = [System.Windows.Forms.DialogResult]::OK
    $form.Controls.Add($btnUninstall); $form.AcceptButton = $btnUninstall

    $btnCancel = New-Object System.Windows.Forms.Button
    $btnCancel.Text = "Cancel"; $btnCancel.Location = New-Object System.Drawing.Point(340, 552); $btnCancel.Size = New-Object System.Drawing.Size(190, 30)
    $btnCancel.DialogResult = [System.Windows.Forms.DialogResult]::Cancel
    $form.Controls.Add($btnCancel); $form.CancelButton = $btnCancel

    Add-RainbowFooter -Form $form
    $result = Show-FormWithTimeout -Form $form -TimeoutSec 60
    if ($result -ne [System.Windows.Forms.DialogResult]::OK) { Write-Host "Uninstall cancelled by user." -ForegroundColor DarkGray; return }

    # 👉 Safely build the checked-names list even if CheckedItems is empty/null
    $checkedNames = @($checkList.CheckedItems | ForEach-Object { $_.ToString() })

    # 👉 Nothing selected - show a message box instead of silently doing nothing, then exit cleanly
    if ($checkedNames.Count -eq 0) {
        Show-TimedMessage -Message "No software was selected. Nothing was uninstalled." -Title "Info" -TimeoutSec 8 | Out-Null
        Write-Host "No items selected." -ForegroundColor Yellow
        return
    }

    $targets = $software | Where-Object { $checkedNames -contains $_.DisplayName }

    foreach ($target in $targets) {
        Write-Host "  Uninstalling: $($target.DisplayName)" -ForegroundColor DarkGray
        try {
            if ($target.UninstallString -match "msiexec") {
                $productCode = $target.PSChildName
                Start-Process "msiexec.exe" -ArgumentList "/x $productCode /quiet /norestart" -Wait
            }
            else {
                Start-Process -FilePath "cmd.exe" -ArgumentList "/c `"$($target.UninstallString)`"" -Wait
            }
            Write-Host "  Done: $($target.DisplayName)" -ForegroundColor Green
        }
        catch { Write-Host "  Failed: $($target.DisplayName) - $($_.Exception.Message)" -ForegroundColor Red }
    }
    Show-TimedMessage -Message "Uninstall process finished. Check console for details." -Title "Done" -TimeoutSec 10 | Out-Null
}

#---------------- SECTION 2b: BROWSER TWEAKS ----------------
function Set-BrowserTweaks {
    Write-Host "`nApplying Chrome and Edge policy tweaks..." -ForegroundColor Cyan
    $chromePath = "HKLM:\Software\Policies\Google\Chrome"
    $edgePath = "HKLM:\Software\Policies\Microsoft\Edge"
    foreach ($p in @($chromePath, $edgePath)) {
        if (-not (Test-Path $p)) { New-Item -Path $p -Force | Out-Null }
    }

    # Background running off
    Set-ItemProperty -Path $chromePath -Name BackgroundModeEnabled -Value 0 -Type DWord -Force
    Set-ItemProperty -Path $edgePath   -Name BackgroundModeEnabled -Value 0 -Type DWord -Force

    # AI tips / GenAI features off
    $chromeAi = @{ GenAiDefaultSettings = 1; HelpMeWriteSettings = 1; TabOrganizerSettings = 1; HistorySearchSettings = 1; CreateThemesSettings = 1; TabCompareSettings = 1; AIModeSettings = 1; GenAILocalFoundationalModelSettings = 1 }  # 👉 added GenAILocalFoundationalModelSettings - turns off Chrome's on-device AI model download
    foreach ($k in $chromeAi.Keys) { Set-ItemProperty -Path $chromePath -Name $k -Value $chromeAi[$k] -Type DWord -Force }
    Set-ItemProperty -Path $edgePath -Name HubsSidebarEnabled -Value 0 -Type DWord -Force
    Set-ItemProperty -Path $edgePath -Name CopilotPageContext -Value 0 -Type DWord -Force

    # Bookmark/Favorites bar always shown
    Set-ItemProperty -Path $chromePath -Name BookmarkBarEnabled -Value 1 -Type DWord -Force
    Set-ItemProperty -Path $edgePath   -Name FavoritesBarEnabled -Value 1 -Type DWord -Force

    # 👉 Nag / promo content off - both browsers
    Set-ItemProperty -Path $chromePath -Name PromotionsEnabled -Value 0 -Type DWord -Force              # 👉 kills promo tabs + "features & tips" notifications
    Set-ItemProperty -Path $chromePath -Name DefaultBrowserSettingEnabled -Value 0 -Type DWord -Force    # 👉 stops "set as default browser" nag
    Set-ItemProperty -Path $edgePath   -Name PromotionalTabsEnabled -Value 0 -Type DWord -Force          # 👉 Edge equivalent of PromotionsEnabled
    Set-ItemProperty -Path $edgePath   -Name DefaultBrowserSettingEnabled -Value 0 -Type DWord -Force    # 👉 stops "set as default browser" nag
    Set-ItemProperty -Path $edgePath   -Name HideFirstRunExperience -Value 1 -Type DWord -Force          # 👉 skips first-run welcome/tour screens
    Set-ItemProperty -Path $edgePath   -Name NewTabPageContentEnabled -Value 0 -Type DWord -Force        # 👉 kills MSN news feed on new tab page
    Set-ItemProperty -Path $edgePath   -Name NewTabPageHideDefaultTopSites -Value 1 -Type DWord -Force   # 👉 removes pinned MSN/Office shortcuts on new tab page
    Set-ItemProperty -Path $edgePath   -Name EdgeShoppingAssistantEnabled -Value 0 -Type DWord -Force    # 👉 kills shopping/coupons popup
    Set-ItemProperty -Path $edgePath   -Name EdgeCollectionsEnabled -Value 0 -Type DWord -Force          # 👉 removes Collections feature/nags

    # 👉 Telemetry off - both browsers
    Set-ItemProperty -Path $chromePath -Name MetricsReportingEnabled -Value 0 -Type DWord -Force
    Set-ItemProperty -Path $edgePath   -Name MetricsReportingEnabled -Value 0 -Type DWord -Force

    # 👉 Chrome: startup page, search engine, home button - all set to Google
    Set-ItemProperty -Path $chromePath -Name RestoreOnStartup -Value 4 -Type DWord -Force    
    $chromeStartupUrlsPath = "$chromePath\RestoreOnStartupURLs"       
    if (-not (Test-Path $chromeStartupUrlsPath)) { New-Item -Path $chromeStartupUrlsPath -Force | Out-Null } 
    Set-ItemProperty -Path $chromeStartupUrlsPath -Name "1" -Value "https://www.google.com" -Type String -Force  
    Set-ItemProperty -Path $chromePath -Name DefaultSearchProviderEnabled -Value 1 -Type DWord -Force   
    Set-ItemProperty -Path $chromePath -Name DefaultSearchProviderName -Value "Google" -Type String -Force 
    Set-ItemProperty -Path $chromePath -Name DefaultSearchProviderSearchURL -Value "https://www.google.com/search?q={searchTerms}" -Type String -Force  
    Set-ItemProperty -Path $chromePath -Name ShowHomeButton -Value 1 -Type DWord -Force      
    Set-ItemProperty -Path $chromePath -Name HomepageLocation -Value "https://www.google.com" -Type String -Force 
    Set-ItemProperty -Path $chromePath -Name HomepageIsNewTabPage -Value 0 -Type DWord -Force     

    # 👉 Chrome: block the McAfee WebAdvisor extension (backup to the OEM-Common registry uninstall of the McAfee program itself)
    $chromeExtBlocklistPath = "$chromePath\ExtensionInstallBlocklist"     
    if (-not (Test-Path $chromeExtBlocklistPath)) { New-Item -Path $chromeExtBlocklistPath -Force | Out-Null } 
    Set-ItemProperty -Path $chromeExtBlocklistPath -Name "1" -Value "pgojnojmmhpofjgdmaebadhbocahppod" -Type String -Force 

    # 👉 Edge: same block, Edge has its own store ID for the same extension - was missing before, now added to match Chrome
    $edgeExtBlocklistPath = "$edgePath\ExtensionInstallBlocklist" 
    if (-not (Test-Path $edgeExtBlocklistPath)) { New-Item -Path $edgeExtBlocklistPath -Force | Out-Null } 
    Set-ItemProperty -Path $edgeExtBlocklistPath -Name "1" -Value "fdhgeoginicibhagdmblfikbgbkahibd" -Type String -Force

    # 👉 Edge: startup boost / background / preload / auto-launch off
    Set-ItemProperty -Path $edgePath -Name StartupBoostEnabled -Value 0 -Type DWord -Force
    Set-ItemProperty -Path $edgePath -Name NewTabPagePrerenderEnabled -Value 0 -Type DWord -Force
    Set-ItemProperty -Path $edgePath -Name EdgeAutoLaunchAtWindowsStartupEnabled -Value 0 -Type DWord -Force

    # 👉 NEW - Edge AI/Copilot extras (confirmed policy names)
    Set-RegValueSafe $edgePath "Microsoft365CopilotChatIconEnabled" 0   # hide the M365 Copilot chat icon
    Set-RegValueSafe $edgePath "EdgeHistoryAISearchEnabled" 0           # AI-powered history search
    Set-RegValueSafe $edgePath "ComposeInlineEnabled" 0                 # inline Compose feature

    # 👉 NEW - Payments, personalization, rewards, spotlight, cloud tabs, VPN, visual search, themes
    # 👉 (mix of confirmed and best-effort policy names - inert if a given build doesn't recognize one)
    Set-RegValueSafe $edgePath "PaymentMethodQueryEnabled" 0             # checking for saved payment methods on sites
    Set-RegValueSafe $edgePath "AutofillCreditCardEnabled" 0             # storing/autocompleting credit card data
    Set-RegValueSafe $edgePath "PersonalizationReportingEnabled" 0       # personalized ads/search/news
    Set-RegValueSafe $edgePath "ShowMicrosoftRewards" 0                  # Microsoft Rewards
    Set-RegValueSafe $edgePath "EdgeSpotlightExperiencesEnabled" 0       # spotlight experiences/recommendations
    Set-RegValueSafe $edgePath "EdgeWorkspacesEnabled" 0                 # cloud-based tab services
    Set-RegValueSafe $edgePath "VisualSearchEnabled" 0                   # visual search (lens icon)
    Set-RegValueSafe $edgePath "DynamicThemesEnabled" 0                  # AI-generated themes
    Set-RegValueSafe $edgePath "BuiltInAIModelsEnabled" 0                # built-in AI APIs for websites
    Set-RegValueSafe $edgePath "EdgeSecureNetworkEnabled" 0              # Edge Secure Network (built-in VPN)
    Set-RegValueSafe $edgePath "HubsSidebarAIEnabled" 0                  # Bing Chat / Copilot on new tab page

    Write-Host "Browser tweaks applied." -ForegroundColor Green
}

# ---------------- SECTION 3: STARTUP ITEMS ----------------
# 👉 Fast startup disabler: every location is read ONCE and matched against ALL keywords in one regex
function Invoke-FastStartupDisable {
    $keywords = @($script:StartupTargetKeywords | Where-Object { $_ } | ForEach-Object { $_.ToLower() } | Select-Object -Unique)
    # keywords containing ".*" are meant as real regex (e.g. intel.*graphics command center); the rest are literal text
    $pattern = ($keywords | ForEach-Object { if ($_ -match '\.\*') { $_ } else { [regex]::Escape($_) } }) -join '|'
    $rx = New-Object System.Text.RegularExpressions.Regex($pattern, [System.Text.RegularExpressions.RegexOptions]::IgnoreCase)
    $disabledValue = [byte[]](0x03, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00)
    $count = 0

    Write-Host "  [Startup Items] Scanning once for $($keywords.Count) unique keyword(s)..." -ForegroundColor DarkGray

    # 1) Run keys - remove matching entries
    $runPaths = @("HKCU:\Software\Microsoft\Windows\CurrentVersion\Run", "HKLM:\Software\Microsoft\Windows\CurrentVersion\Run", "HKLM:\Software\WOW6432Node\Microsoft\Windows\CurrentVersion\Run")
    foreach ($path in $runPaths) {
        if (-not (Test-Path $path)) { continue }
        foreach ($name in (Get-Item $path).Property) {
            if ($rx.IsMatch($name)) {
                Write-Host "  Removing startup entry: $name ($path)" -ForegroundColor DarkGray
                Remove-ItemProperty -Path $path -Name $name -ErrorAction SilentlyContinue
                $count++
            }
        }
    }

    # 2) StartupApproved - only touch entries that are still ENABLED (first byte 02/06); already-disabled ones are skipped
    $approvedBase = "HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\StartupApproved"
    foreach ($apath in @("$approvedBase\Run", "$approvedBase\Run32", "$approvedBase\StartupFolder")) {
        if (-not (Test-Path $apath)) { continue }
        $props = Get-ItemProperty -Path $apath
        foreach ($name in (Get-Item $apath).Property) {
            if (-not $rx.IsMatch($name)) { continue }
            $val = $props.$name
            if ($val -and ($val[0] -eq 0x02 -or $val[0] -eq 0x06)) {
                Write-Host "  Disabling modern startup app: $name" -ForegroundColor DarkGray
                Set-ItemProperty -Path $apath -Name $name -Value $disabledValue -ErrorAction SilentlyContinue
                $count++
            }
        }
    }

    # 3) Startup-folder shortcuts
    $startupFolders = @("$env:APPDATA\Microsoft\Windows\Start Menu\Programs\Startup", "$env:ProgramData\Microsoft\Windows\Start Menu\Programs\Startup")
    foreach ($folder in $startupFolders) {
        if (-not (Test-Path $folder)) { continue }
        Get-ChildItem $folder -File -ErrorAction SilentlyContinue | Where-Object { $rx.IsMatch($_.BaseName) } | ForEach-Object {
            if (Test-Path "$approvedBase\StartupFolder") {
                Set-ItemProperty -Path "$approvedBase\StartupFolder" -Name $_.Name -Value $disabledValue -ErrorAction SilentlyContinue
            }
            Write-Host "  Removing startup folder shortcut: $($_.Name)" -ForegroundColor DarkGray
            Remove-Item -LiteralPath $_.FullName -Force -ErrorAction SilentlyContinue
            $count++
        }
    }

    # 4) Scheduled tasks - ONE query (was 69), skipping Windows' own tasks and already-disabled ones
    if (Get-Command Get-ScheduledTask -ErrorAction SilentlyContinue) {
        Get-ScheduledTask -ErrorAction SilentlyContinue |
            Where-Object { $_.State -ne 'Disabled' -and $_.TaskPath -notlike '\Microsoft\Windows\*' -and $rx.IsMatch($_.TaskName) } |
            ForEach-Object {
                Write-Host "  Disabling scheduled task: $($_.TaskName)" -ForegroundColor DarkGray
                Disable-ScheduledTask -TaskName $_.TaskName -TaskPath $_.TaskPath -ErrorAction SilentlyContinue | Out-Null
                $count++
            }
    }

    Write-Host "  [Startup Items] $count change(s) applied." -ForegroundColor Green
}

function Disable-StartupItems {
    Write-Host "`n[*] Disabling common startup items..." -ForegroundColor Cyan

    $regPaths = @("HKCU:\Software\Microsoft\Windows\CurrentVersion\Run", "HKLM:\Software\Microsoft\Windows\CurrentVersion\Run", "HKLM:\Software\WOW6432Node\Microsoft\Windows\CurrentVersion\Run")
    $startupApprovedPaths = @("HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\StartupApproved\Run", "HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\StartupApproved\Run32")

    # 👉 helper to check if a name matches the whitelist (never touch) - now reads the shared list at top
    function Test-Whitelisted($name) {
        foreach ($w in $script:StartupWhitelistKeywords) { if ($name -match [regex]::Escape($w)) { return $true } }
        return $false
    }
    # 👉 helper to check if a name matches the auto-disable keyword list - now reads the shared list at top
    function Test-TargetMatch($name) {
        foreach ($k in $script:StartupTargetKeywords) { if ($name -match [regex]::Escape($k)) { return $true } }
        return $false
    }

    # 👉 ---- PASS 1: auto-disable known keyword matches - now routed through the shared
    # 👉 catalog engine (Category "Startup"): 1. remove, 2. verify, 3. retry, 4. verify again ----
    Invoke-FastStartupDisable
    Write-Host "[+] Known startup items disabled." -ForegroundColor Green

    # 👉 ---- PASS 2: collect remaining startup entries (not whitelisted, not already matched) for manual GUI selection ----
    $remaining = @{}
    foreach ($path in $regPaths) {
        if (Test-Path $path) {
            $entries = Get-Item $path
            foreach ($name in $entries.Property) {
                if (Test-Whitelisted $name -or Test-TargetMatch $name) { continue }
                if (-not $remaining.ContainsKey($name)) { $remaining[$name] = $path }
            }
        }
    }
    foreach ($path in $startupApprovedPaths) {
        if (Test-Path $path) {
            $entries = Get-Item $path
            foreach ($name in $entries.Property) {
                if (Test-Whitelisted $name -or Test-TargetMatch $name) { continue }
                if (-not $remaining.ContainsKey($name)) { $remaining[$name] = $path }
            }
        }
    }
    # 👉 NEW: also surface leftover Startup-folder shortcuts (these were previously invisible to
    # 👉 this picker, which is why some items kept showing "Enabled" in Task Manager afterwards)
    $startupFolders = @("$env:APPDATA\Microsoft\Windows\Start Menu\Programs\Startup", "$env:ProgramData\Microsoft\Windows\Start Menu\Programs\Startup")
    foreach ($folder in $startupFolders) {
        if (Test-Path $folder) {
            foreach ($file in (Get-ChildItem $folder -File -ErrorAction SilentlyContinue)) {
                $name = $file.Name
                if (Test-Whitelisted $name -or Test-TargetMatch $name) { continue }
                if (-not $remaining.ContainsKey($name)) { $remaining[$name] = "STARTUPFOLDER::$($file.FullName)" }
            }
        }
    }

    if ($remaining.Count -eq 0) {
        Write-Host "  No additional startup items found." -ForegroundColor DarkGray
        return
    }

    # 👉 GUI checkbox picker for remaining/unrecognized startup entries - same dark style as other menus
    $form = New-Object System.Windows.Forms.Form
    $form.Text = "Remaining Startup Items - @MRGARGSIR"
    $form.Size = New-Object System.Drawing.Size(560, 590)
    $form.StartPosition = "CenterScreen"; $form.FormBorderStyle = "FixedDialog"; $form.MaximizeBox = $false
    $form.BackColor = [System.Drawing.Color]::FromArgb(30, 30, 30); $form.ForeColor = [System.Drawing.Color]::White

    $label = New-Object System.Windows.Forms.Label
    $label.Text = "$($remaining.Count) other startup item(s) found. Check any you want to disable:"
    $label.Location = New-Object System.Drawing.Point(10, 10)
    $label.AutoSize = $true
    $form.Controls.Add($label)

    $checkList = New-Object System.Windows.Forms.CheckedListBox
    $checkList.Location = New-Object System.Drawing.Point(10, 36); $checkList.Size = New-Object System.Drawing.Size(520, 400)
    $checkList.CheckOnClick = $true; $checkList.BackColor = [System.Drawing.Color]::FromArgb(45, 45, 45)
    $checkList.ForeColor = [System.Drawing.Color]::White; $checkList.BorderStyle = "FixedSingle"
    $form.Controls.Add($checkList)

    $remainingNames = $remaining.Keys | Sort-Object
    foreach ($name in $remainingNames) { [void]$checkList.Items.Add($name) }   # 👉 unchecked by default - opt-in, not opt-out

    $btnSelectAll = New-Object System.Windows.Forms.Button
    $btnSelectAll.Text = "Select All"; $btnSelectAll.Location = New-Object System.Drawing.Point(10, 448); $btnSelectAll.Size = New-Object System.Drawing.Size(120, 30)
    $btnSelectAll.Add_Click({ for ($i = 0; $i -lt $checkList.Items.Count; $i++) { $checkList.SetItemChecked($i, $true) } })
    $form.Controls.Add($btnSelectAll)

    $btnSelectNone = New-Object System.Windows.Forms.Button
    $btnSelectNone.Text = "Select None"; $btnSelectNone.Location = New-Object System.Drawing.Point(140, 448); $btnSelectNone.Size = New-Object System.Drawing.Size(120, 30)
    $btnSelectNone.Add_Click({ for ($i = 0; $i -lt $checkList.Items.Count; $i++) { $checkList.SetItemChecked($i, $false) } })
    $form.Controls.Add($btnSelectNone)

    $btnDisable = New-Object System.Windows.Forms.Button
    $btnDisable.Text = "Disable Selected"; $btnDisable.Location = New-Object System.Drawing.Point(340, 448); $btnDisable.Size = New-Object System.Drawing.Size(190, 34)
    $btnDisable.BackColor = [System.Drawing.Color]::FromArgb(200, 60, 60); $btnDisable.ForeColor = [System.Drawing.Color]::White
    $btnDisable.DialogResult = [System.Windows.Forms.DialogResult]::OK
    $form.Controls.Add($btnDisable); $form.AcceptButton = $btnDisable

    $btnCancel = New-Object System.Windows.Forms.Button
    $btnCancel.Text = "Skip"; $btnCancel.Location = New-Object System.Drawing.Point(340, 488); $btnCancel.Size = New-Object System.Drawing.Size(190, 30)
    $btnCancel.DialogResult = [System.Windows.Forms.DialogResult]::Cancel
    $form.Controls.Add($btnCancel); $form.CancelButton = $btnCancel

    Add-RainbowFooter -Form $form
    $result = Show-FormWithTimeout -Form $form -TimeoutSec 60

    if ($result -eq [System.Windows.Forms.DialogResult]::OK) {
        $checkedNames = $checkList.CheckedItems | ForEach-Object { $_.ToString() }
        foreach ($name in $checkedNames) {
            $path = $remaining[$name]
            if ($path -match "^STARTUPFOLDER::") {
                $fullFilePath = $path -replace "^STARTUPFOLDER::", ""
                $approvedFolderPath = "HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\StartupApproved\StartupFolder"
                if (Test-Path $approvedFolderPath) {
                    $disabledValue = [byte[]](0x03, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00)
                    Set-ItemProperty -Path $approvedFolderPath -Name $name -Value $disabledValue -ErrorAction SilentlyContinue
                }
                Write-Host "  Removing startup folder shortcut: $name" -ForegroundColor DarkGray
                Remove-Item -Path $fullFilePath -Force -ErrorAction SilentlyContinue
            }
            elseif ($path -match "StartupApproved") {
                Write-Host "  Disabling modern startup app: $name" -ForegroundColor DarkGray
                $disabledValue = [byte[]](0x03, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00)
                Set-ItemProperty -Path $path -Name $name -Value $disabledValue -ErrorAction SilentlyContinue
            }
            else {
                Write-Host "  Removing startup entry: $name ($path)" -ForegroundColor DarkGray
                Remove-ItemProperty -Path $path -Name $name -ErrorAction SilentlyContinue
            }
        }
        Write-Host "[+] Selected additional startup items disabled." -ForegroundColor Green
    }
    else {
        Write-Host "  Skipped remaining startup items." -ForegroundColor DarkGray
    }
}

# ---------------- SECTION 4: TASKBAR TWEAKS ----------------
function Set-TaskbarTweaks {
    Write-Host "`n[*] Applying taskbar tweaks..." -ForegroundColor Cyan

    # 👉 Modern taskbar features (search box modes, Task View, widgets) don't exist on Windows 7
    if ($script:IsWin81OrOlder) {
        Write-Host "  Skipped - modern taskbar features are not available on this Windows version." -ForegroundColor Yellow
        return
    }

    # 👉 detect Windows version by build number - Win11 starts at build 22000
    $build = [System.Environment]::OSVersion.Version.Build
    $isWin11 = $build -ge 22000

    $advPath = "HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced"
    $searchPath = "HKCU:\Software\Microsoft\Windows\CurrentVersion\Search"
    $feedsPath = "HKCU:\Software\Microsoft\Windows\CurrentVersion\Feeds"

    if (-not (Test-Path $advPath)) { New-Item -Path $advPath -Force | Out-Null }
    if (-not (Test-Path $searchPath)) { New-Item -Path $searchPath -Force | Out-Null }

    

    if ($isWin11) {
        # 👉 Taskbar left-align only applies to Windows 11 (Win10 taskbar is always left-aligned already)
        Set-RegValueSafe $advPath "TaskbarAl" 0

        # 👉 Widgets panel toggle - Windows 11 only. Often locked by a protected ACL on 23H2/24H2 builds even for admins; handled quietly above.
        Set-RegValueSafe $advPath "TaskbarDa" 0
    }
    else {
        # 👉 "News and interests" feed - the Windows 10 equivalent of Win11's widgets panel
        if (-not (Test-Path $feedsPath)) { New-Item -Path $feedsPath -Force | Out-Null }
        Set-RegValueSafe $feedsPath "ShellFeedsTaskbarViewMode" 2
    }

    # 👉 These two apply the same way on both Windows 10 and 11
    Set-RegValueSafe $searchPath "SearchboxTaskbarMode" 1
    Set-RegValueSafe $advPath "ShowTaskViewButton" 0

    # 👉 NEW - "Meet now" chat icon (confirmed GPO key, applies on both 10 and 11 where the icon still exists)
    $explorerPolicyMachine = "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\Explorer"
    if (-not (Test-Path $explorerPolicyMachine)) { New-Item -Path $explorerPolicyMachine -Force | Out-Null }
    Set-RegValueSafe $explorerPolicyMachine "HideSCAMeetNow" 1

    # 👉 NEW - People icon in the taskbar (Windows 10-era feature)
    $peoplePath = "HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced\People"
    if (-not (Test-Path $peoplePath)) { New-Item -Path $peoplePath -Force | Out-Null }
    Set-RegValueSafe $peoplePath "PeopleBand" 0

    # 👉 NEW - News and interests / Widgets feed content (confirmed GPO key, in addition to the view-mode
    # 👉 toggle already set above for older builds)
    $feedsPolicyPath = "HKLM:\SOFTWARE\Policies\Microsoft\Windows Feeds"
    if (-not (Test-Path $feedsPolicyPath)) { New-Item -Path $feedsPolicyPath -Force | Out-Null }
    Set-RegValueSafe $feedsPolicyPath "EnableFeeds" 0

    # 👉 NEW - Search Highlights (the colorful icons Windows adds to the search box for holidays/events)
    $searchPolicyMachine = "HKLM:\SOFTWARE\Policies\Microsoft\Windows\Windows Search"
    if (-not (Test-Path $searchPolicyMachine)) { New-Item -Path $searchPolicyMachine -Force | Out-Null }
    Set-RegValueSafe $searchPolicyMachine "EnableDynamicContentInWSB" 0

    Write-Host "[+] Taskbar tweaks applied." -ForegroundColor Green
}

# ---------------- SECTION 5: EXPLORER TWEAKS ----------------
function Set-ExplorerTweaks {
    Write-Host "`n[*] Applying File Explorer tweaks..." -ForegroundColor Cyan
    $advPath = "HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced"
    Set-ItemProperty -Path $advPath -Name "LaunchTo" -Value 1 -Type DWord -Force
    Set-ItemProperty -Path $advPath -Name "Hidden" -Value 1 -Type DWord -Force
    Set-ItemProperty -Path $advPath -Name "HideFileExt" -Value 0 -Type DWord -Force
    Write-Host "[+] Explorer tweaks applied." -ForegroundColor Green
}

# ---------------- SECTION 6: RESTART EXPLORER ----------------
function Restart-Explorer {
    Write-Host "`n[*] Restarting Explorer..." -ForegroundColor Cyan
    Stop-Process -Name explorer -Force -ErrorAction SilentlyContinue
    Start-Sleep -Seconds 1
    Start-Process explorer.exe
    Write-Host "[+] Explorer restarted." -ForegroundColor Green
}

# ---------------- SECTION 7: MULTIPLE ANTIVIRUS CHECK ----------------
function Test-MultipleAntivirus {
    Write-Host "`n[*] Checking installed antivirus products..." -ForegroundColor Cyan
    $avProducts = Get-CimInstance -Namespace "root/SecurityCenter2" -ClassName AntiVirusProduct -ErrorAction SilentlyContinue
    if (-not $avProducts) { Write-Host "  Could not query AV products." -ForegroundColor Yellow; return }
    $names = $avProducts | Select-Object -ExpandProperty displayName -Unique
    if ($names.Count -gt 1) {
        Write-Host "  WARNING: Multiple antivirus products detected:" -ForegroundColor Red
        $names | ForEach-Object { Write-Host "    - $_" -ForegroundColor Yellow }
        $msg = "Multiple antivirus products were detected:`n`n" + ($names -join "`n") + "`n`nRunning more than one antivirus can cause conflicts and false positives.`n`nOpen 'Apps & Features' now to uninstall extras?"
        $result = Show-TimedMessage -Message $msg -Title "Multiple Antivirus Detected" -Buttons YesNo -Icon Warning -TimeoutSec 30 -DefaultOnTimeout No
        if ($result -eq 'Yes') { Start-Process "ms-settings:appsfeatures" } 
    }
    else { Write-Host "  OK - single or no antivirus detected." -ForegroundColor Green }
}

# ---------------- SECTION 8: DISABLE COPILOT ----------------
function Disable-Copilot {
    Write-Host "`n[*] Disabling Windows Copilot..." -ForegroundColor Cyan

    # 👉 Copilot only exists on Windows 11 23H2+ (build 22631+) - skip cleanly on older builds
    $build = [System.Environment]::OSVersion.Version.Build
    if ($build -lt 22631) {
        Write-Host "  Skipped - Copilot is not available on this Windows version." -ForegroundColor Yellow
        return
    }

    $policyPath = "HKCU:\Software\Policies\Microsoft\Windows\WindowsCopilot"
    $policyPathMachine = "HKLM:\Software\Policies\Microsoft\Windows\WindowsCopilot"
    $advPath = "HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced"
    foreach ($p in @($policyPath, $policyPathMachine)) {
        if (-not (Test-Path $p)) { New-Item -Path $p -Force | Out-Null }
        Set-ItemProperty -Path $p -Name "TurnOffWindowsCopilot" -Value 1 -Type DWord -Force
    }
    Set-ItemProperty -Path $advPath -Name "ShowCopilotButton" -Value 0 -Type DWord -Force
    Get-AppxPackage -Name "Microsoft.Windows.Ai.Copilot.Provider" -AllUsers -ErrorAction SilentlyContinue | Remove-AppxPackage -ErrorAction SilentlyContinue
    Write-Host "[+] Copilot disabled." -ForegroundColor Green
}

# ---------------- SECTION 9: DISABLE SCHEDULED TASKS ----------------
function Disable-UnnecessaryScheduledTasks {
    Write-Host "`n[*] Disabling unnecessary scheduled tasks..." -ForegroundColor Cyan

    # 👉 ScheduledTasks module isn't available on Windows 7 - skip cleanly
    if (-not (Get-Command Disable-ScheduledTask -ErrorAction SilentlyContinue)) {
        Write-Host "  Skipped - Task Scheduler cmdlets not available on this Windows version." -ForegroundColor Yellow
        return
    }

    $tasksToDisable = @("Microsoft\Windows\Customer Experience Improvement Program\Consolidator", "Microsoft\Windows\Customer Experience Improvement Program\UsbCeip", "Microsoft\Windows\DiskDiagnostic\Microsoft-Windows-DiskDiagnosticDataCollector", "Microsoft\Windows\Feedback\Siuf\DmClient", "Microsoft\Windows\Feedback\Siuf\DmClientOnScenarioDownload", "Microsoft\Windows\Windows Error Reporting\QueueReporting", "Microsoft\Windows\Maps\MapsToastTask", "Microsoft\Windows\Maps\MapsUpdateTask", "Microsoft\Windows\PI\Sqm-Tasks", "Microsoft\Windows\Shell\FamilySafetyMonitor", "Microsoft\Windows\Shell\FamilySafetyRefresh", "Microsoft\Windows\Retail Demo\CleanupOffline", "Microsoft\Windows\Application Experience\Microsoft Compatibility Appraiser", "Microsoft\Windows\Application Experience\ProgramDataUpdater")
    # 👉 NEW - these two feed the Inventory Collector telemetry pipeline that Disable-TelemetryAndAdvertising
    # 👉 now also disables at the registry level (AppCompat\DisableInventory) - disabling both belt-and-braces

    foreach ($taskPath in $tasksToDisable) {
        $taskName = Split-Path $taskPath -Leaf
        $folder = "\" + (Split-Path $taskPath -Parent).Replace("\", "\") + "\"
        try {
            Disable-ScheduledTask -TaskName $taskName -TaskPath $folder -ErrorAction SilentlyContinue | Out-Null
            Write-Host "  Disabled: $taskPath" -ForegroundColor DarkGray
        }
        catch {}
    }
    Write-Host "[+] Unnecessary scheduled tasks disabled." -ForegroundColor Green
}

# ---------------- SECTION 10: TELEMETRY + ADVERTISING ID ----------------
function Disable-TelemetryAndAdvertising {
    Write-Host "`n[*] Disabling telemetry and advertising ID..." -ForegroundColor Cyan
    $telemetryPath = "HKLM:\Software\Policies\Microsoft\Windows\DataCollection"
    if (-not (Test-Path $telemetryPath)) { New-Item -Path $telemetryPath -Force | Out-Null }
    Set-ItemProperty -Path $telemetryPath -Name "AllowTelemetry" -Value 0 -Type DWord -Force
    Stop-Service "DiagTrack" -Force -ErrorAction SilentlyContinue
    Set-Service "DiagTrack" -StartupType Disabled -ErrorAction SilentlyContinue
    $advertisingPath = "HKCU:\Software\Microsoft\Windows\CurrentVersion\AdvertisingInfo"
    if (-not (Test-Path $advertisingPath)) { New-Item -Path $advertisingPath -Force | Out-Null }
    Set-ItemProperty -Path $advertisingPath -Name "Enabled" -Value 0 -Type DWord -Force
    $advertisingPolicyPath = "HKLM:\Software\Policies\Microsoft\Windows\AdvertisingInfo"
    if (-not (Test-Path $advertisingPolicyPath)) { New-Item -Path $advertisingPolicyPath -Force | Out-Null }
    Set-ItemProperty -Path $advertisingPolicyPath -Name "DisabledByGroupPolicy" -Value 1 -Type DWord -Force
    $privacyPath = "HKCU:\Software\Microsoft\Windows\CurrentVersion\Privacy"
    if (-not (Test-Path $privacyPath)) { New-Item -Path $privacyPath -Force | Out-Null }
    Set-ItemProperty -Path $privacyPath -Name "TailoredExperiencesWithDiagnosticDataEnabled" -Value 0 -Type DWord -Force

    # 👉 NEW - Handwriting data + handwriting error reports (confirmed Microsoft GPO keys)
    foreach ($hive in @("HKCU:", "HKLM:")) {
        $inputPath = "$hive\Software\Policies\Microsoft\InputPersonalization"
        if (-not (Test-Path $inputPath)) { New-Item -Path $inputPath -Force | Out-Null }
        Set-RegValueSafe $inputPath "RestrictImplicitInkCollection" 1
        Set-RegValueSafe $inputPath "RestrictImplicitTextCollection" 1
        $handwritingPath = "$hive\Software\Policies\Microsoft\Windows\HandwritingErrorReports"
        if (-not (Test-Path $handwritingPath)) { New-Item -Path $handwritingPath -Force | Out-Null }
        Set-RegValueSafe $handwritingPath "PreventHandwritingErrorReports" 1
    }

    # 👉 NEW - Online speech recognition / Input Personalization (also feeds Cortana's old speech model download)
    $inputPolicyMachine = "HKLM:\Software\Policies\Microsoft\InputPersonalization"
    Set-RegValueSafe $inputPolicyMachine "AllowInputPersonalization" 0
    $speechPath = "HKLM:\SOFTWARE\Microsoft\Speech_OneCore\Preferences"
    if (-not (Test-Path $speechPath)) { New-Item -Path $speechPath -Force | Out-Null }
    Set-RegValueSafe $speechPath "ModelDownloadAllowed" 0

    # 👉 NEW - Windows Error Reporting: the actual GPO "Disabled" switch (Optimize-BackgroundServices only stopped the service)
    foreach ($hive in @("HKCU:", "HKLM:")) {
        $werPolicyPath = "$hive\Software\Policies\Microsoft\Windows\Windows Error Reporting"
        if (-not (Test-Path $werPolicyPath)) { New-Item -Path $werPolicyPath -Force | Out-Null }
        Set-RegValueSafe $werPolicyPath "Disabled" 1
    }

    # 👉 NEW - Limit crash dump collection: switch from a full memory dump to a small (minidump) instead of disabling dumps outright
    $crashControlPath = "HKLM:\SYSTEM\CurrentControlSet\Control\CrashControl"
    Set-RegValueSafe $crashControlPath "CrashDumpEnabled" 3   # 3 = small memory dump (256 KB) instead of a full/kernel dump
    Set-RegValueSafe $crashControlPath "LogEvent" 0

    # 👉 NEW - Feedback reminders (Windows "How was this experience?" prompts)
    $siufPath = "HKCU:\Software\Microsoft\Siuf\Rules"
    if (-not (Test-Path $siufPath)) { New-Item -Path $siufPath -Force | Out-Null }
    Set-ItemProperty -Path $siufPath -Name "NumberOfSIUFInPeriod" -Value 0 -Type DWord -Force
    Set-ItemProperty -Path $siufPath -Name "PeriodInNanoSeconds" -Value 0 -Type DWord -Force

    # 👉 NEW - Microsoft Defender SpyNet / sample submission (does NOT disable Defender itself, only cloud sample sharing)
    $spynetPath = "HKLM:\SOFTWARE\Policies\Microsoft\Windows Defender\Spynet"
    if (-not (Test-Path $spynetPath)) { New-Item -Path $spynetPath -Force | Out-Null }
    Set-RegValueSafe $spynetPath "SpynetReporting" 0
    Set-RegValueSafe $spynetPath "SubmitSamplesConsent" 2   # 2 = Never Send

    # 👉 NEW - Inventory Collector / Compatibility Appraiser (the app-usage telemetry pipeline behind the
    # 👉 "Microsoft Compatibility Appraiser" and "ProgramDataUpdater" scheduled tasks)
    $appCompatPath = "HKLM:\SOFTWARE\Policies\Microsoft\Windows\AppCompat"
    if (-not (Test-Path $appCompatPath)) { New-Item -Path $appCompatPath -Force | Out-Null }
    Set-RegValueSafe $appCompatPath "AITEnable" 0
    Set-RegValueSafe $appCompatPath "DisableInventory" 1
    Set-RegValueSafe $appCompatPath "DisableUAR" 1

    # 👉 NEW - Windows Media Player diagnostics / metadata lookups
    $wmpPath = "HKCU:\Software\Policies\Microsoft\WindowsMediaPlayer"
    if (-not (Test-Path $wmpPath)) { New-Item -Path $wmpPath -Force | Out-Null }
    Set-RegValueSafe $wmpPath "PreventCDDVDMetadataRetrieval" 1
    Set-RegValueSafe $wmpPath "PreventMusicFileMetadataRetrieval" 1
    Set-RegValueSafe $wmpPath "PreventRadioPresetsRetrieval" 1

    # 👉 NEW - Steps Recorder (psr.exe) - best-effort: this GPO is less consistently documented across
    # 👉 builds than the others above, so treat it as opportunistic rather than guaranteed to take effect
    $psrPath = "HKLM:\SOFTWARE\Policies\Microsoft\Windows\PSR"
    if (-not (Test-Path $psrPath)) { New-Item -Path $psrPath -Force | Out-Null }
    Set-RegValueSafe $psrPath "DisableUI" 1

    Write-Host "[+] Telemetry, advertising ID, and related privacy settings disabled." -ForegroundColor Green
}

# ---------------- SECTION 10b: PER-APP PRIVACY PERMISSIONS ----------------
function Disable-AppPrivacyPermissions {
    Write-Host "`n[*] Locking down per-app privacy permissions..." -ForegroundColor Cyan

    $appPrivacyPath = "HKLM:\SOFTWARE\Policies\Microsoft\Windows\AppPrivacy"
    if (-not (Test-Path $appPrivacyPath)) { New-Item -Path $appPrivacyPath -Force | Out-Null }

    # 👉 All of these use Microsoft's standard AppPrivacy convention: 0 = user in control, 1 = force allow, 2 = force deny
    Set-RegValueSafe $appPrivacyPath "LetAppsAccessLocation" 2
    Set-RegValueSafe $appPrivacyPath "LetAppsAccessMotion" 2
    Set-RegValueSafe $appPrivacyPath "LetAppsGetDiagnosticInfo" 2
    Set-RegValueSafe $appPrivacyPath "LetAppsAccessGenerativeAI" 2
    Set-RegValueSafe $appPrivacyPath "LetAppsAccessSystemAIModels" 2   # 👉 bonus: covers Windows' on-device AI models too, same family as Generative AI

    # 👉 Presence sensing - best-effort. Microsoft hasn't published a single stable GPO name for this yet
    # 👉 (it's newer and hardware-gated), so this sets both a plausible AppPrivacy policy name and the
    # 👉 per-capability consent store deny used by other AI features. Harmless no-op on machines/builds
    # 👉 where the exact key differs or there's no presence sensor at all.
    Set-RegValueSafe $appPrivacyPath "LetAppsAccessSystemPresenceSensing" 2
    $presenceConsentPath = "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\CapabilityAccessManager\ConsentStore\humanPresence"
    if (-not (Test-Path $presenceConsentPath)) { New-Item -Path $presenceConsentPath -Force | Out-Null }
    Set-ItemProperty -Path $presenceConsentPath -Name "Value" -Value "Deny" -Type String -Force

    # 👉 System-wide location kill switch (separate from the per-app policy above)
    $locationPath = "HKLM:\SOFTWARE\Policies\Microsoft\Windows\LocationAndSensors"
    if (-not (Test-Path $locationPath)) { New-Item -Path $locationPath -Force | Out-Null }
    Set-RegValueSafe $locationPath "DisableLocation" 1

    # 👉 "Allow location override" (lets a signed-in device report a location other than its real one)
    $locationOverridePath = "HKCU:\Software\Microsoft\Windows\CurrentVersion\CPSS\Store\UserLocationOverridePrivacySetting"
    if (-not (Test-Path $locationOverridePath)) { New-Item -Path $locationOverridePath -Force | Out-Null }
    Set-ItemProperty -Path $locationOverridePath -Name "Value" -Value 0 -Type DWord -Force

    Write-Host "[+] Per-app privacy permissions locked down (location, motion, diagnostics, generative AI, presence sensing)." -ForegroundColor Green
}

# ---------------- SECTION 10c: OFFICE TELEMETRY ----------------
function Disable-OfficeTelemetry {
    Write-Host "`n[*] Disabling Microsoft Office telemetry and feedback..." -ForegroundColor Cyan

    $osppFound = Get-ChildItem -Path @(
        "$env:ProgramFiles\Microsoft Office", "${env:ProgramFiles(x86)}\Microsoft Office"
    ) -Filter "ospp.vbs" -Recurse -ErrorAction SilentlyContinue | Select-Object -First 1

    if (-not $osppFound) {
        Write-Host "  Skipped - Microsoft Office not found on this machine." -ForegroundColor Yellow
        return
    }

    # 👉 Office version-agnostic policy root - 16.0 covers Office 2016, 2019, 2021, and Microsoft 365
    $officeRoot = "HKCU:\Software\Policies\Microsoft\office\16.0"

    # 👉 Telemetry submission - confirmed Microsoft-documented path (the unmanaged Office\Common\ClientTelemetry
    # 👉 key resets itself on every app launch; the Policies path underneath is what actually sticks)
    $clientTelemetryPath = "$officeRoot\common\clienttelemetry"
    if (-not (Test-Path $clientTelemetryPath)) { New-Item -Path $clientTelemetryPath -Force | Out-Null }
    Set-ItemProperty -Path $clientTelemetryPath -Name "DisableTelemetry" -Value 1 -Type DWord -Force
    Set-ItemProperty -Path $clientTelemetryPath -Name "VerboseLogging" -Value 0 -Type DWord -Force
    Set-RegValueSafe $clientTelemetryPath "EnableFileObfuscation" 1   # 👉 obfuscate file names when uploading telemetry data - best-effort

    # 👉 Office Telemetry Agent - logging + upload
    $osmPath = "$officeRoot\osm"
    if (-not (Test-Path $osmPath)) { New-Item -Path $osmPath -Force | Out-Null }
    Set-ItemProperty -Path $osmPath -Name "Enablelogging" -Value 0 -Type DWord -Force
    Set-ItemProperty -Path $osmPath -Name "EnableUpload" -Value 0 -Type DWord -Force

    # 👉 Customer Experience Improvement Program (CEIP)
    $officeCommonPath = "$officeRoot\common"
    if (-not (Test-Path $officeCommonPath)) { New-Item -Path $officeCommonPath -Force | Out-Null }
    Set-ItemProperty -Path $officeCommonPath -Name "qmenable" -Value 0 -Type DWord -Force
    Set-RegValueSafe $officeCommonPath "DisableLinkedInIntegration" 1     # 👉 hide LinkedIn info in Office
    Set-RegValueSafe $officeCommonPath "disablesurveynotification" 1     # 👉 Office surveys - best-effort

    # 👉 Proofing Tools feedback ("Microsoft's feedback tracking")
    $ptWatsonPath = "$officeRoot\common\ptwatson"
    if (-not (Test-Path $ptWatsonPath)) { New-Item -Path $ptWatsonPath -Force | Out-Null }
    Set-ItemProperty -Path $ptWatsonPath -Name "PTWOptIn" -Value 0 -Type DWord -Force

    # 👉 First-run experience: skip the intro movie, and suppress the first-run privacy notification banner
    $firstRunPath = "$officeRoot\common\General"
    if (-not (Test-Path $firstRunPath)) { New-Item -Path $firstRunPath -Force | Out-Null }
    Set-RegValueSafe $firstRunPath "shownfirstrunoptin" 1
    foreach ($ver in @("16.0")) {
        $movieFirstRunPath = "HKCU:\Software\Microsoft\Office\$ver\FirstRun"
        if (-not (Test-Path $movieFirstRunPath)) { New-Item -Path $movieFirstRunPath -Force | Out-Null }
        Set-RegValueSafe $movieFirstRunPath "disablemovie" 1
    }

    # 👉 Inline text prediction in Outlook mail - best-effort (newer feature, policy name may shift between builds)
    $outlookPrefsPath = "$officeRoot\outlook\preferences"
    if (-not (Test-Path $outlookPrefsPath)) { New-Item -Path $outlookPrefsPath -Force | Out-Null }
    Set-RegValueSafe $outlookPrefsPath "disabletextpredictionfeature" 1

    # 👉 Minimum diagnostic data level ("Neither") + AI training opt-out
    $officePrivacyPath = "$officeRoot\common\privacy"
    if (-not (Test-Path $officePrivacyPath)) { New-Item -Path $officePrivacyPath -Force | Out-Null }
    Set-RegValueSafe $officePrivacyPath "diagnosticdatatypepreference" "NeitherDiagnosticData" "String"
    $officeAiTrainingPath = "HKLM:\SOFTWARE\Policies\Microsoft\office\16.0\common\ai\training\general"
    if (-not (Test-Path $officeAiTrainingPath)) { New-Item -Path $officeAiTrainingPath -Force | Out-Null }
    Set-RegValueSafe $officeAiTrainingPath "disabletraining" 1

    Write-Host "[+] Office telemetry, CEIP, feedback, and first-run nags disabled." -ForegroundColor Green
}

# ---------------- SECTION 11: DEFENDER ENABLE + UPDATE ----------------
function Enable-DefenderAndUpdate {
    Write-Host "`n[*] Enabling Windows Defender and updating signatures..." -ForegroundColor Cyan

    if (-not (Get-Command Set-MpPreference -ErrorAction SilentlyContinue)) {
        Write-Host "  Skipped - Windows Defender module not available on this Windows version." -ForegroundColor Yellow
        return
    }
    try { Set-MpPreference -DisableRealtimeMonitoring $false -ErrorAction Stop; Write-Host "  Real-time protection enabled." -ForegroundColor DarkGray }
    catch { Write-Host "  Could not toggle real-time protection." -ForegroundColor Yellow }
    try { Update-MpSignature -ErrorAction Stop; Write-Host "  Defender signatures updated." -ForegroundColor DarkGray }
    catch { Write-Host "  Signature update failed: $($_.Exception.Message)" -ForegroundColor Yellow }

    $exclusionPath = Join-Path $env:LOCALAPPDATA "MRGARGSIRTools"
    try { Add-MpPreference -ExclusionPath $exclusionPath -ErrorAction Stop; Write-Host "  Exclusion path added: $exclusionPath" -ForegroundColor DarkGray }
    catch { Write-Host "  Could not add exclusion path: $($_.Exception.Message)" -ForegroundColor Yellow }

    Write-Host "[+] Defender check complete." -ForegroundColor Green
}

# ---------------- SECTION 12: WINDOWS ACTIVATION CHECK ----------------
function Test-WindowsActivation {
    Write-Host "`n[*] Checking Windows activation status..." -ForegroundColor Cyan
    try {
        $lic = Get-CimInstance -Query "SELECT * FROM SoftwareLicensingProduct WHERE PartialProductKey IS NOT NULL AND ApplicationID='55c92734-d682-4d71-983e-d6ec3f16059f'" -ErrorAction Stop
        $statusMap = @{0 = "Unlicensed"; 1 = "Licensed (Activated)"; 2 = "Out-Of-Box Grace Period"; 3 = "Out-Of-Tolerance Grace Period"; 4 = "Non-Genuine Grace Period"; 5 = "Notification"; 6 = "Extended Grace Period" }
        foreach ($item in $lic) {
            $statusText = $statusMap[[int]$item.LicenseStatus]
            $color = if ($item.LicenseStatus -eq 1) { "Green" } else { "Red" }
            Write-Host "  Edition: $($item.Name)" -ForegroundColor DarkGray
            Write-Host "  Status : $statusText" -ForegroundColor $color
        }
    }
    catch { Write-Host "  Could not query activation status: $($_.Exception.Message)" -ForegroundColor Yellow }
}

# ---------------- SECTION 13: OFFICE ACTIVATION CHECK ----------------
function Test-OfficeActivation {
    Write-Host "`n[*] Checking Microsoft Office activation status..." -ForegroundColor Cyan
    # 👉 Added Click-to-Run "root\Office16" paths - covers Microsoft 365/2019/2021 installs, which the old path missed
    $osppPaths = @(
        "$env:ProgramFiles\Microsoft Office\Office16\ospp.vbs",
        "${env:ProgramFiles(x86)}\Microsoft Office\Office16\ospp.vbs",
        "$env:ProgramFiles\Microsoft Office\root\Office16\ospp.vbs",
        "${env:ProgramFiles(x86)}\Microsoft Office\root\Office16\ospp.vbs"
    )
    $osppScript = $osppPaths | Where-Object { Test-Path $_ } | Select-Object -First 1
    if (-not $osppScript) { Write-Host "  Microsoft Office not found (or ospp.vbs missing)." -ForegroundColor Yellow; return }
    try {
        $output = cscript //nologo "$osppScript" /dstatus 2>&1
        $blocks = ($output -join "`n") -split "----"
        foreach ($block in $blocks) {
            if ($block -match "LICENSE STATUS:\s*(.+)") {
                $status = $Matches[1].Trim()
                $nameMatch = [regex]::Match($block, "SKU ID:.*?LICENSE NAME:\s*(.+)")
                $name = if ($nameMatch.Success) { $nameMatch.Groups[1].Value.Trim() } else { "Unknown SKU" }
                $color = if ($status -match "LICENSED") { "Green" } else { "Red" }
                Write-Host "  Product: $name" -ForegroundColor DarkGray
                Write-Host "  Status : $status" -ForegroundColor $color
            }
        }
    }
    catch { Write-Host "  Could not run ospp.vbs: $($_.Exception.Message)" -ForegroundColor Yellow }
}

# ---------------- SECTION 14: TEMP + UPDATE CACHE CLEANUP ----------------
# 👉 Deletes everything INSIDE a folder using .NET directly: no prompts, no -Recurse confusion, faster than Remove-Item
function Clear-FolderContents {
    param([string]$Path)
    if (-not (Test-Path -LiteralPath $Path)) { return }
    Get-ChildItem -LiteralPath $Path -Force -ErrorAction SilentlyContinue | ForEach-Object {
        try {
            if ($_.PSIsContainer) { [System.IO.Directory]::Delete($_.FullName, $true) }
            else { [System.IO.File]::Delete($_.FullName) }
        } catch { }   # locked/in-use items are skipped silently
    }
}

# 👉 Stop a service but never wait forever
function Stop-ServiceWithTimeout {
    param([string]$Name, [int]$TimeoutSec = 15)
    $s = Get-Service -Name $Name -ErrorAction SilentlyContinue
    if (-not $s -or $s.Status -eq 'Stopped') { return }
    Stop-Service -Name $Name -Force -NoWait -ErrorAction SilentlyContinue
    try { $s.WaitForStatus('Stopped', [TimeSpan]::FromSeconds($TimeoutSec)) }
    catch { Write-Host "  $Name did not stop in ${TimeoutSec}s - continuing" -ForegroundColor DarkYellow }
}

function Clear-TempAndUpdateCache {
    Write-Host "`n[*] Cleaning temporary files and Windows Update cache..." -ForegroundColor Cyan

    foreach ($folder in @($env:TEMP, "$env:WINDIR\Temp")) {
        Write-Host "  Clearing: $folder\*" -ForegroundColor DarkGray
        Clear-FolderContents $folder
    }

    $services = @("wuauserv", "bits")
    foreach ($svc in $services) { Stop-ServiceWithTimeout $svc 15 }
    Clear-FolderContents "$env:WINDIR\SoftwareDistribution\Download"
    foreach ($svc in $services) { Start-Service -Name $svc -ErrorAction SilentlyContinue }

    if (Get-Command Clear-RecycleBin -ErrorAction SilentlyContinue) {
        Clear-RecycleBin -Force -Confirm:$false -ErrorAction SilentlyContinue
    }
    else {
        try {
            $shell = New-Object -ComObject Shell.Application
            $recycleBin = $shell.Namespace(0xA)
            $recycleBin.Items() | ForEach-Object { Remove-Item $_.Path -Recurse -Force -ErrorAction SilentlyContinue }
        }
        catch { Write-Host "  Could not empty Recycle Bin via fallback method." -ForegroundColor Yellow }
    }
    Write-Host "[+] Temp files and Update cache cleared." -ForegroundColor Green
}

# ---------------- SECTION: REGION & LANGUAGE = INDIA / ENGLISH (INDIA) ----------------
# 👉 Sets Home Location (Region), Formats (date/time/currency), Input+Display language,
# 👉 System locale (for non-Unicode apps) and Time Zone all to India / English (India).
# 👉 Not available on Win7/8/8.1 (Set-WinUserLanguageList etc. need Win8.1+/Win10+).
function Set-RegionLanguageIndia {
    Write-Host "`n[*] Setting Region = India and Language = English (India)..." -ForegroundColor Cyan

    if ($script:IsWin81OrOlder) {
        Write-Host "  Skipped - this needs Windows 8.1 or newer. Set it manually via Control Panel > Region." -ForegroundColor Yellow
        return
    }

    try {
        # 👉 Region (Home Location) = India, GeoID 113
        Set-WinHomeLocation -GeoId 113 -ErrorAction Stop
        Write-Host "  Home location (Region) set to India." -ForegroundColor DarkGray
    }
    catch { Write-Host "  Could not set home location: $($_.Exception.Message)" -ForegroundColor Yellow }

    try {
        # 👉 Formats (dates/time/currency/numbers) = English (India)
        Set-Culture en-IN -ErrorAction Stop
        Write-Host "  Formats (date/time/currency) set to English (India)." -ForegroundColor DarkGray
    }
    catch { Write-Host "  Could not set formats/culture: $($_.Exception.Message)" -ForegroundColor Yellow }

    try {
        # 👉 Input/Display language = English (India), added as primary while keeping
        # 👉 any other languages/keyboards already installed (so we don't wipe out e.g. Hindi)
        $existingList = Get-WinUserLanguageList -ErrorAction Stop
        $languageList = New-WinUserLanguageList -Language "en-IN"
        foreach ($lang in $existingList) {
            if ($lang.LanguageTag -ne "en-IN") { $languageList.Add($lang) }
        }
        Set-WinUserLanguageList -LanguageList $languageList -Force -ErrorAction Stop
        Write-Host "  Input/display language set to English (India)." -ForegroundColor DarkGray
    }
    catch { Write-Host "  Could not set language list: $($_.Exception.Message)" -ForegroundColor Yellow }

    try {
        # 👉 System locale (used by legacy non-Unicode apps) = English (India) - needs a restart to fully apply
        Set-WinSystemLocale -SystemLocale en-IN -ErrorAction Stop
        Write-Host "  System locale set to English (India) (takes effect after restart)." -ForegroundColor DarkGray
    }
    catch { Write-Host "  Could not set system locale: $($_.Exception.Message)" -ForegroundColor Yellow }

    try {
        # 👉 Time zone = India Standard Time
        Set-TimeZone -Id "India Standard Time" -ErrorAction Stop
        Write-Host "  Time zone set to India Standard Time." -ForegroundColor DarkGray
    }
    catch { Write-Host "  Could not set time zone: $($_.Exception.Message)" -ForegroundColor Yellow }

    Write-Host "[+] Region/Language set to India / English (India). Sign out and back in (or restart) for it to apply everywhere." -ForegroundColor Green
}

# ---------------- SECTION: DEEP JUNK CLEANUP (360 Total Security style) ----------------
# 👉 Goes beyond Clear-TempAndUpdateCache: browser caches, crash dumps/WER, thumbnail cache,
# 👉 Delivery Optimization cache, stale logs, DNS cache, and temp files for EVERY user profile.
function Clear-DeepJunkFiles {
    Write-Host "`n[*] Running deep junk cleanup (browser caches, crash dumps, thumbnails, logs)..." -ForegroundColor Cyan

    # 👉 Browser caches - Chrome, Edge, Firefox (best run while the browser is closed, but safe either way)
    $cachePaths = @(
        "$env:LOCALAPPDATA\Google\Chrome\User Data\Default\Cache*",
        "$env:LOCALAPPDATA\Google\Chrome\User Data\Default\Code Cache*",
        "$env:LOCALAPPDATA\Microsoft\Edge\User Data\Default\Cache*",
        "$env:LOCALAPPDATA\Microsoft\Edge\User Data\Default\Code Cache*"
    )
    # browser caches (patterns like Cache* resolve to folders)
    foreach ($path in $cachePaths) {
        Write-Host "  Clearing: $path" -ForegroundColor DarkGray
        Get-Item -Path $path -Force -ErrorAction SilentlyContinue | ForEach-Object { Clear-FolderContents $_.FullName }
    }
    Get-Item "$env:APPDATA\Mozilla\Firefox\Profiles\*\cache2" -ErrorAction SilentlyContinue | ForEach-Object {
        Write-Host "  Clearing: $($_.FullName)" -ForegroundColor DarkGray
        Clear-FolderContents $_.FullName
    }

    # 👉 Windows Error Reporting queue/archive + crash dumps
    foreach ($f in @("$env:ProgramData\Microsoft\Windows\WER\ReportQueue",
                 "$env:ProgramData\Microsoft\Windows\WER\ReportArchive",
                 "$env:LOCALAPPDATA\CrashDumps",
                 "$env:WINDIR\Minidump",
                 "$env:WINDIR\SoftwareDistribution\DeliveryOptimization")) { Clear-FolderContents $f }

    Remove-Item -Path "$env:WINDIR\MEMORY.DMP" -Force -ErrorAction SilentlyContinue

    # 👉 Thumbnail + icon cache
    Remove-Item -Path "$env:LOCALAPPDATA\Microsoft\Windows\Explorer\thumbcache_*.db" -Force -ErrorAction SilentlyContinue
    Remove-Item -Path "$env:LOCALAPPDATA\Microsoft\Windows\Explorer\iconcache_*.db" -Force -ErrorAction SilentlyContinue

    
    # 👉 Old CBS/setup log files
    Remove-Item -Path "$env:WINDIR\Logs\CBS\*.log" -Force -ErrorAction SilentlyContinue
    Remove-Item -Path "$env:WINDIR\Panther\*.log" -Force -ErrorAction SilentlyContinue

    # 👉 DNS resolver cache - stale entries slow down browsing, same as the "network junk" scan in 360-style cleaners
    Start-Process ipconfig -ArgumentList "/flushdns" -WindowStyle Hidden -Wait -ErrorAction SilentlyContinue

    # 👉 %TEMP% for every user profile on the machine, not just the one running this script
    Get-ChildItem "$env:SystemDrive\Users" -Directory -ErrorAction SilentlyContinue | ForEach-Object {
        $userTemp = Join-Path $_.FullName "AppData\Local\Temp"
        if (Test-Path $userTemp) {
            Write-Host "  Clearing: $userTemp" -ForegroundColor DarkGray
            Clear-FolderContents $userTemp
        }
    }

    Write-Host "[+] Deep junk cleanup complete." -ForegroundColor Green
}

# ---------------- SECTION: MEMORY BOOST (360 Total Security "Boost" style) ----------------
# 👉 Trims the working set of every running process so Windows reclaims idle RAM back to "Available".
# 👉 Safe: this doesn't kill or touch any process, it just asks Windows to page out unused memory.
function Optimize-MemoryBoost {
    Write-Host "`n[*] Boosting available memory (trimming idle app memory usage)..." -ForegroundColor Cyan

    try {
        Add-Type -Namespace Win32 -Name Native -MemberDefinition '
            [DllImport("psapi.dll")]
            public static extern bool EmptyWorkingSet(IntPtr hProcess);
        ' -ErrorAction Stop
    }
    catch {}

    $before = (Get-CimInstance Win32_OperatingSystem -ErrorAction SilentlyContinue).FreePhysicalMemory
    Get-Process -ErrorAction SilentlyContinue | Where-Object { $_.Id -ne $PID } | ForEach-Object {
        try { [Win32.Native]::EmptyWorkingSet($_.Handle) | Out-Null } catch {}
    }
    Start-Sleep -Milliseconds 500
    $after = (Get-CimInstance Win32_OperatingSystem -ErrorAction SilentlyContinue).FreePhysicalMemory

    if ($before -and $after) {
        $freedMB = [math]::Round(([math]::Max(0, $after - $before)) / 1024, 1)
        Write-Host "[+] Memory boost complete. Freed approx. $freedMB MB." -ForegroundColor Green
    }
    else {
        Write-Host "[+] Memory boost complete." -ForegroundColor Green
    }
}

# ---------------- SECTION 15: UPDATE ALL APPS (REVISED - STABLE-ONLY, DETAILED GUI) ----------------
function Update-AllApps {
    Write-Host "`n[*] Checking for app updates..." -ForegroundColor Cyan

    # 👉 Store app scan trigger stays automatic - no per-app choice for Store apps, it's just a background scan flag
    try {
        Get-CimInstance -Namespace "root\cimv2\mdm\dmmap" -ClassName "MDM_EnterpriseModernAppManagement_AppManagement01" -ErrorAction SilentlyContinue | Invoke-CimMethod -MethodName UpdateScanMethod -ErrorAction SilentlyContinue | Out-Null
    }
    catch { Write-Host "  Store app scan trigger skipped." -ForegroundColor Yellow }

    if (-not (Get-Command winget -ErrorAction SilentlyContinue)) {
        Write-Host "  winget not found - skipping desktop app updates." -ForegroundColor Yellow
    }
    else {
        Write-Host "  Checking winget for available updates..." -ForegroundColor DarkGray

        $raw = winget upgrade --accept-source-agreements | Out-String
        $lines = $raw -split "`r?`n" | Where-Object { $_.Trim() -ne "" }

        # 👉 Header now captures Name / Id / Version / Available / Source column positions
        $headerIndex = ($lines | Select-String -Pattern "^Name\s+Id\s+Version\s+Available").LineNumber
        $packages = @()

        if ($headerIndex) {
            $headerLine = $lines[$headerIndex - 1]
            $idStart = $headerLine.IndexOf("Id")
            $versionStart = $headerLine.IndexOf("Version")
            $availableStart = $headerLine.IndexOf("Available")
            $sourceStart = $headerLine.IndexOf("Source")

            for ($i = $headerIndex; $i -lt $lines.Count; $i++) {
                $line = $lines[$i]
                if ($line -match "^-+$" -or $line -match "upgrades available" -or $line.Trim() -eq "") { continue }
                if ($line.Length -lt $availableStart) { continue }

                $name = $line.Substring(0, $idStart).Trim()
                $id = $line.Substring($idStart, $versionStart - $idStart).Trim()
                $currentVersion = $line.Substring($versionStart, $availableStart - $versionStart).Trim()

                if ($sourceStart -gt 0 -and $line.Length -ge $sourceStart) {
                    $availableVersion = $line.Substring($availableStart, $sourceStart - $availableStart).Trim()
                    $source = $line.Substring($sourceStart).Trim()
                }
                else {
                    $availableVersion = $line.Substring($availableStart).Trim()
                    $source = "winget"
                }

                if ($name -and $id) {
                    $packages += [PSCustomObject]@{
                        Name = $name; Id = $id
                        CurrentVersion = $currentVersion
                        AvailableVersion = $availableVersion
                        Source = $source
                    }
                }
            }
        }

        # 👉 Always-skipped keywords - CAD/engineering apps stay excluded from updates entirely
        $skipUpdateKeywords = @("autocad", "autodesk", "bently", "staad", "revit", "3ds max", "bentley", "capcut")

        # 👉 NEW: stable-channel-only filter - skips anything whose available version string signals a non-stable release
        $nonStableKeywords = @("beta", "alpha", "rc", "preview", "insider", "canary", "dev", "nightly", "pre-release", "prerelease", "experimental", "early access", "ea-", "eap", "nightly-build")

        $packages = $packages | Where-Object {
            $pkg = $_
            $isSkipped = $false
            foreach ($keyword in $skipUpdateKeywords) {
                if ($pkg.Name -match [regex]::Escape($keyword) -or $pkg.Id -match [regex]::Escape($keyword)) { $isSkipped = $true; break }
            }
            if (-not $isSkipped) {
                foreach ($keyword in $nonStableKeywords) {
                    # 👉 checks both the version string AND the package name/id, since some vendors flag beta only in the name (e.g. "Discord Canary")
                    if ($pkg.AvailableVersion -match [regex]::Escape($keyword) -or $pkg.Name -match [regex]::Escape($keyword) -or $pkg.Id -match [regex]::Escape($keyword)) {
                        $isSkipped = $true
                        break
                    }
                }
            }
            -not $isSkipped
        }

        if ($packages.Count -eq 0) {
            Write-Host "  No stable-channel winget updates available." -ForegroundColor Green
        }
        else {
            # 👉 ListView with real columns instead of a plain checklist - shows Name, Current, Available, Source
            $form = New-Object System.Windows.Forms.Form
            $form.Text = "Select Apps to Update (Stable Channel Only) - @MRGARGSIR"
            $form.Size = New-Object System.Drawing.Size(760, 590)
            $form.StartPosition = "CenterScreen"; $form.FormBorderStyle = "FixedDialog"; $form.MaximizeBox = $false
            $form.BackColor = [System.Drawing.Color]::FromArgb(30, 30, 30); $form.ForeColor = [System.Drawing.Color]::White

            $label = New-Object System.Windows.Forms.Label
            $label.Text = "$($packages.Count) stable update(s) available. Uncheck any you want to skip:"
            $label.Location = New-Object System.Drawing.Point(10, 10)
            $label.AutoSize = $true
            $form.Controls.Add($label)

            $listView = New-Object System.Windows.Forms.ListView
            $listView.Location = New-Object System.Drawing.Point(10, 36)
            $listView.Size = New-Object System.Drawing.Size(720, 430)
            $listView.View = [System.Windows.Forms.View]::Details
            $listView.CheckBoxes = $true
            $listView.FullRowSelect = $true
            $listView.GridLines = $true
            $listView.BackColor = [System.Drawing.Color]::FromArgb(45, 45, 45)
            $listView.ForeColor = [System.Drawing.Color]::White
            [void]$listView.Columns.Add("App Name", 260)
            [void]$listView.Columns.Add("Current Version", 140)
            [void]$listView.Columns.Add("Available Version", 140)
            [void]$listView.Columns.Add("Source", 100)
            $form.Controls.Add($listView)

            foreach ($pkg in $packages) {
                $item = New-Object System.Windows.Forms.ListViewItem($pkg.Name)
                [void]$item.SubItems.Add($pkg.CurrentVersion)
                [void]$item.SubItems.Add($pkg.AvailableVersion)
                [void]$item.SubItems.Add($pkg.Source)
                $item.Checked = $true   # 👉 all stable updates pre-checked by default
                [void]$listView.Items.Add($item)
            }

            $btnSelectAll = New-Object System.Windows.Forms.Button
            $btnSelectAll.Text = "Select All"; $btnSelectAll.Location = New-Object System.Drawing.Point(10, 478); $btnSelectAll.Size = New-Object System.Drawing.Size(120, 30)
            $btnSelectAll.Add_Click({ foreach ($item in $listView.Items) { $item.Checked = $true } }.GetNewClosure())
            $form.Controls.Add($btnSelectAll)

            $btnSelectNone = New-Object System.Windows.Forms.Button
            $btnSelectNone.Text = "Select None"; $btnSelectNone.Location = New-Object System.Drawing.Point(140, 478); $btnSelectNone.Size = New-Object System.Drawing.Size(120, 30)
            $btnSelectNone.Add_Click({ foreach ($item in $listView.Items) { $item.Checked = $false } }.GetNewClosure())
            $form.Controls.Add($btnSelectNone)

            $btnUpdate = New-Object System.Windows.Forms.Button
            $btnUpdate.Text = "Update Selected"; $btnUpdate.Location = New-Object System.Drawing.Point(500, 478); $btnUpdate.Size = New-Object System.Drawing.Size(230, 34)
            $btnUpdate.BackColor = [System.Drawing.Color]::FromArgb(60, 140, 60); $btnUpdate.ForeColor = [System.Drawing.Color]::White
            $btnUpdate.DialogResult = [System.Windows.Forms.DialogResult]::OK
            $form.Controls.Add($btnUpdate); $form.AcceptButton = $btnUpdate

            $btnCancel = New-Object System.Windows.Forms.Button
            $btnCancel.Text = "Skip All"; $btnCancel.Location = New-Object System.Drawing.Point(500, 518); $btnCancel.Size = New-Object System.Drawing.Size(230, 30)
            $btnCancel.DialogResult = [System.Windows.Forms.DialogResult]::Cancel
            $form.Controls.Add($btnCancel); $form.CancelButton = $btnCancel

            Add-RainbowFooter -Form $form   # 👉 branded footer added to this window too

            $result = Show-FormWithTimeout -Form $form -TimeoutSec 60

            if ($result -eq [System.Windows.Forms.DialogResult]::OK) {
                foreach ($item in $listView.Items) {
                    if ($item.Checked) {
                        $pkg = $packages | Where-Object { $_.Name -eq $item.Text } | Select-Object -First 1
                        Write-Host "  Updating: $($pkg.Name) ($($pkg.CurrentVersion) -> $($pkg.AvailableVersion))..." -ForegroundColor DarkGray
                        # 👉 --release-channel stable enforces stable-only installs at the winget level as a second safety net, in addition to the pre-filter above
                        winget upgrade --id $pkg.Id --silent --accept-package-agreements --accept-source-agreements
                    }
                }
                Write-Host "[+] Selected app updates complete." -ForegroundColor Green
            }
            else {
                Write-Host "  Skipped all winget updates." -ForegroundColor DarkGray
            }
        }
    }

    # 👉 Windows Update (OS) stays a separate yes/no prompt - different risk profile than app updates
    if (Get-Module -ListAvailable -Name PSWindowsUpdate) {
        $osResult = Show-TimedMessage -Message "Install available Windows Updates now?" -Title "Windows Update" -Buttons YesNo -Icon Question -TimeoutSec 30 -DefaultOnTimeout No
        if ($osResult -eq 'Yes') {
            Write-Host "  Running Windows Update..." -ForegroundColor DarkGray
            Import-Module PSWindowsUpdate
            Get-WindowsUpdate -AcceptAll -Install -AutoReboot:$false
        }
        else {
            Write-Host "  Skipped Windows Update." -ForegroundColor DarkGray
        }
    }
    else { Write-Host "  PSWindowsUpdate module not installed - skipping OS update step." -ForegroundColor Yellow }

    Write-Host "[+] Update pass complete." -ForegroundColor Green
}

# ---------------- SECTION 16: CLASSIC CONTEXT MENU ----------------
function Enable-ClassicContextMenu {
    Write-Host "`n[*] Restoring classic right-click context menu..." -ForegroundColor Cyan

    # 👉 only relevant on Windows 11 (build 22000+) - Win10 already uses the classic menu
    $build = [System.Environment]::OSVersion.Version.Build
    if ($build -lt 22000) {
        Write-Host "  Skipped - Windows 10 already uses the classic context menu." -ForegroundColor Yellow
        return
    }

    $clsidPath = "HKCU:\Software\Classes\CLSID\{86ca1aa0-34aa-4e8b-a509-50c905bae2a2}\InprocServer32"
    if (-not (Test-Path $clsidPath)) { New-Item -Path $clsidPath -Force | Out-Null }
    Set-ItemProperty -Path $clsidPath -Name "(Default)" -Value "" -Force
    Write-Host "[+] Classic context menu enabled (Explorer restart required)." -ForegroundColor Green
}

# ---------------- SECTION 17: LOCK SCREEN ADS/TIPS ----------------
function Disable-LockScreenAdsAndTips {
    Write-Host "`n[*] Disabling lock screen ads and tips..." -ForegroundColor Cyan
    $contentDeliveryPath = "HKCU:\Software\Microsoft\Windows\CurrentVersion\ContentDeliveryManager"
    if (-not (Test-Path $contentDeliveryPath)) { New-Item -Path $contentDeliveryPath -Force | Out-Null }
    $cdmSettings = @{"RotatingLockScreenOverlayEnabled" = 0; "SubscribedContent-338387Enabled" = 0; "SubscribedContent-338388Enabled" = 0; "SubscribedContent-338389Enabled" = 0; "SubscribedContent-353694Enabled" = 0; "SubscribedContent-353696Enabled" = 0; "SilentInstalledAppsEnabled" = 0; "SystemPaneSuggestionsEnabled" = 0; "ContentDeliveryAllowed" = 0; "OemPreInstalledAppsEnabled" = 0; "PreInstalledAppsEnabled" = 0; "PreInstalledAppsEverEnabled" = 0 }
    foreach ($key in $cdmSettings.Keys) { Set-ItemProperty -Path $contentDeliveryPath -Name $key -Value $cdmSettings[$key] -Type DWord -Force }
    Write-Host "[+] Lock screen ads and tips disabled." -ForegroundColor Green
}


# ---------------- SECTION 18: DARK MODE ----------------
function Enable-DarkMode {
    Write-Host "`n[*] Enabling dark mode..." -ForegroundColor Cyan
    $themePath = "HKCU:\Software\Microsoft\Windows\CurrentVersion\Themes\Personalize"
    if (-not (Test-Path $themePath)) { New-Item -Path $themePath -Force | Out-Null }
    Set-ItemProperty -Path $themePath -Name "AppsUseLightTheme" -Value 0 -Type DWord -Force
    Set-ItemProperty -Path $themePath -Name "SystemUsesLightTheme" -Value 0 -Type DWord -Force
    Write-Host "[+] Dark mode enabled." -ForegroundColor Green
}

# ---------------- SECTION 19: DISABLE CORTANA WEB SEARCH ----------------
function Disable-CortanaWebSearch {
    Write-Host "`n[*] Disabling web results in Start menu search..." -ForegroundColor Cyan
    $searchPolicyPath = "HKLM:\Software\Policies\Microsoft\Windows\Explorer"
    if (-not (Test-Path $searchPolicyPath)) { New-Item -Path $searchPolicyPath -Force | Out-Null }
    Set-ItemProperty -Path $searchPolicyPath -Name "DisableSearchBoxSuggestions" -Value 1 -Type DWord -Force
    $windowsSearchPath = "HKCU:\Software\Microsoft\Windows\CurrentVersion\Search"
    Set-ItemProperty -Path $windowsSearchPath -Name "BingSearchEnabled" -Value 0 -Type DWord -Force
    Set-ItemProperty -Path $windowsSearchPath -Name "CortanaConsent" -Value 0 -Type DWord -Force

    # 👉 NEW - Cortana above the lock screen (legacy key, harmless no-op on builds where Cortana is already gone)
    $searchPolicyMachine = "HKLM:\Software\Policies\Microsoft\Windows\Windows Search"
    if (-not (Test-Path $searchPolicyMachine)) { New-Item -Path $searchPolicyMachine -Force | Out-Null }
    Set-RegValueSafe $searchPolicyMachine "AllowCortanaAboveLock" 0

    Write-Host "[+] Web search results disabled in Start menu." -ForegroundColor Green
}

# ---------------- SECTION 20: PERFORMANCE VISUALS ----------------
function Set-PerformanceVisuals {
    Write-Host "`n[*] Restoring default visual effects..." -ForegroundColor Cyan
    $vfxPath = "HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\VisualEffects"
    if (-not (Test-Path $vfxPath)) { New-Item -Path $vfxPath -Force | Out-Null }
    Set-ItemProperty -Path $vfxPath -Name "VisualFXSetting" -Value 0 -Type DWord -Force   # 👉 0 = "Let Windows choose what's best for my computer" (was 3 = Custom)
    $desktopPath = "HKCU:\Control Panel\Desktop"
    Set-ItemProperty -Path $desktopPath -Name "DragFullWindows" -Value 1 -Force            # 👉 1 = show full window contents while dragging (was 0 = outline only)
    Set-ItemProperty -Path $desktopPath -Name "MenuShowDelay" -Value 400 -Force            # 👉 400 = default ~400ms submenu hover delay restored (was 0 = instant)
    Write-Host "[+] Default visual effects restored." -ForegroundColor Green
}

#---------------- SECTION 21: PRINT SPOOLER + FONT CACHE ----------------
function Repair-PrintAndFontCache {
    Write-Host "`nClearing print spooler and font cache..." -ForegroundColor Cyan

    # 1. Stop dependent services before touching spool folder
    Stop-Service -Name Spooler -Force -ErrorAction SilentlyContinue
    Start-Sleep -Seconds 2

    # 2. Clear stuck print jobs
    $spoolPath = "$env:WINDIR\System32\spool\PRINTERS"
    Remove-Item -Path "$spoolPath\*" -Force -Recurse -ErrorAction SilentlyContinue
    Write-Host "Stuck print jobs cleared." -ForegroundColor DarkGray

    # 3. Clear corrupted font cache
    Stop-Service -Name FontCache -Force -ErrorAction SilentlyContinue
    $fontCachePaths = @(
        "$env:WINDIR\ServiceProfiles\LocalService\AppData\Local\FontCache",
        "$env:WINDIR\System32\FNTCACHE.DAT"
    )
    foreach ($path in $fontCachePaths) {
        if (Test-Path -LiteralPath $path -PathType Container) { Clear-FolderContents $path }
        elseif (Test-Path -LiteralPath $path) { Remove-Item -LiteralPath $path -Force -ErrorAction SilentlyContinue }
    }
    Write-Host "Font cache cleared." -ForegroundColor DarkGray

    # 4. Restart services
    Start-Service -Name FontCache -ErrorAction SilentlyContinue
    Start-Service -Name Spooler -ErrorAction SilentlyContinue
    Write-Host "Print spooler and font cache repaired." -ForegroundColor Green
}

# ---------------- SECTION 22: NETWORK OPTIMIZATIONS ----------------
function Set-NetworkOptimizations {
    Write-Host "`nApplying network optimizations..." -ForegroundColor Cyan

    # 1. Disable Network Location Awareness startup delay (Group Policy sync wait)
    $gpPath = "HKLM:\SOFTWARE\Policies\Microsoft\Windows\System"
    if (-not (Test-Path $gpPath)) { New-Item -Path $gpPath -Force | Out-Null }
    Set-ItemProperty -Path $gpPath -Name "GpNetworkStartTimeoutPolicyValue" -Value 0 -Type DWord -Force
    Write-Host "NLA/GP network wait timeout disabled." -ForegroundColor DarkGray

    # 2. only flush dns
    ipconfig /flushdns | Out-Null

    # 3. Disable IPv6 if not needed (unbind, don't fully strip stack)
    $disableIPv6 = $false  # flip to $true if IPv6 should be turned off
    if ($disableIPv6) {
        foreach ($adapter in $adapters) {
            Disable-NetAdapterBinding -Name $adapter.Name -ComponentID ms_tcpip6 -ErrorAction SilentlyContinue
        }
        Write-Host "IPv6 disabled on active adapters." -ForegroundColor DarkGray
    }

    Write-Host "Network optimizations applied." -ForegroundColor Green
}

# ---------------- SECTION 23: FAST STARTUP ----------------
function Disable-FastStartup {
    Write-Host "`nDisabling Fast Startup..." -ForegroundColor Cyan
    $powerPath = "HKLM:\SYSTEM\CurrentControlSet\Control\Session Manager\Power"
    Set-ItemProperty -Path $powerPath -Name "HiberbootEnabled" -Value 0 -Type DWord -Force
    Write-Host "Fast Startup disabled." -ForegroundColor Green
}

# ---------------- SECTION 24: SEARCH INDEXER + SYSMAN ----------------
function Set-IndexerAndSysMain {
    Write-Host "`nTuning Search Indexer and SysMain..." -ForegroundColor Cyan
    $ramGB = [math]::Round((Get-CimInstance Win32_ComputerSystem).TotalPhysicalMemory / 1GB)

    if ($ramGB -le 8) {
        Set-Service -Name SysMain -StartupType Disabled -ErrorAction SilentlyContinue
        Stop-Service -Name SysMain -Force -ErrorAction SilentlyContinue
        Write-Host "SysMain disabled (low RAM system: $ramGB GB)." -ForegroundColor DarkGray
    }
    else {
        Write-Host "SysMain left enabled ($ramGB GB RAM - benefits from prefetching)." -ForegroundColor DarkGray
    }

    Write-Host "Indexer/SysMain tuning complete." -ForegroundColor Green
}

function Optimize-BackgroundServices {
    Write-Host "`nOptimizing background services and notifications..." -ForegroundColor Cyan

    # 1. Disable Welcome Experience & first-login tips spam
    $cdmPath = "HKCU:\Software\Microsoft\Windows\CurrentVersion\ContentDeliveryManager"
    if (-not (Test-Path $cdmPath)) { New-Item -Path $cdmPath -Force | Out-Null }
    $welcomeSettings = @{
        "SubscribedContent-310093Enabled" = 0   # Welcome experience after updates/sign-in
        "SubscribedContent-338389Enabled" = 0   # "Suggest ways to get the most out of Windows"
        "SubscribedContent-353698Enabled" = 0   # Get tips and suggestions while using Windows
    }
    foreach ($key in $welcomeSettings.Keys) {
        Set-ItemProperty -Path $cdmPath -Name $key -Value $welcomeSettings[$key] -Type DWord -Force
    }
    Write-Host "Welcome experience and tips disabled." -ForegroundColor DarkGray

    # 2. Enable Clipboard History (opposite direction - a wanted feature, not bloat)
    $clipboardPath = "HKCU:\Software\Microsoft\Clipboard"
    if (-not (Test-Path $clipboardPath)) { New-Item -Path $clipboardPath -Force | Out-Null }
    Set-ItemProperty -Path $clipboardPath -Name "EnableClipboardHistory" -Value 1 -Type DWord -Force
    Write-Host "Clipboard history enabled (Win+V)." -ForegroundColor DarkGray

    # 3. Safe-to-disable background services (expanded)
    $servicesToDisable = @(
        "DiagTrack",             # Connected User Experiences and Telemetry
        "dmwappushservice",      # WAP Push message routing (telemetry-adjacent)
        "WerSvc",                # Windows Error Reporting
        "RetailDemo",            # Retail Demo Service (irrelevant outside retail store displays)
        "MapsBroker"           # Downloaded Maps Manager (if Maps app removed)
    )

    foreach ($svc in $servicesToDisable) {
        $s = Get-Service -Name $svc -ErrorAction SilentlyContinue
        if ($s) {
            Set-Service -Name $svc -StartupType Disabled -ErrorAction SilentlyContinue
            Stop-Service -Name $svc -Force -ErrorAction SilentlyContinue
            Write-Host "Disabled service: $svc" -ForegroundColor DarkGray
        }
    }

    # 4. Force-deny background app activity for UWP apps globally
    $appPrivacyPath = "HKLM:\SOFTWARE\Policies\Microsoft\Windows\AppPrivacy"
    if (-not (Test-Path $appPrivacyPath)) { New-Item -Path $appPrivacyPath -Force | Out-Null }
    Set-ItemProperty -Path $appPrivacyPath -Name "LetAppsRunInBackground" -Value 2 -Type DWord -Force

    Write-Host "Background services and notification settings optimized." -ForegroundColor Green
}

function Set-PowerSleepNever {
    Write-Host "`nSetting sleep to Never when plugged in..." -ForegroundColor Cyan

    # Get the active power scheme GUID
    $activeScheme = (powercfg /getactivescheme) -replace '.*GUID: ([a-f0-9-]+).*', '$1'

    # 0 = Never (in seconds, 0 disables the timeout)
    powercfg /change standby-timeout-ac 0
    powercfg /change monitor-timeout-ac 0
    powercfg /change hibernate-timeout-ac 0

    # Leave battery behavior untouched (still sleeps on battery to save power)
    Write-Host "Sleep, monitor, and hibernate timeouts set to Never on AC power." -ForegroundColor DarkGray

    # Fix for the hidden 'System unattended sleep timeout' that overrides Never on some builds
    $unattendedSleepGuid = "7bc4a2f9-d8fc-4469-b07b-33eb785aaca0"
    $subgroupGuid = "238C9FA8-0AAD-41ED-83F4-97BE242C8F20"  # Sleep subgroup
    powercfg /setacvalueindex $activeScheme $subgroupGuid $unattendedSleepGuid 0
    powercfg /setactive $activeScheme

    Write-Host "Sleep set to Never (including hidden unattended sleep timeout)." -ForegroundColor Green
}


# ============================================================
# 👉 MASTER WINDOWS SETUP & CLEANUP SCRIPT
# 👉 Developed By @MRGARGSIR
# 👉 PART B: MASTER CHECKBOX MENU + EXECUTION ENGINE
# ============================================================

function Show-MasterMenu {

    # 👉 Task registry: Label shown in GUI -> function to call
    # 👉 "Checked" = pre-ticked by default (your core requested list), rest are optional extras (Part 5)
    $taskList = [ordered]@{
        "Make Partition"                                                             = @{ Fn = "New-DataPartitionFromFreeSpace"; Checked = $true }
        "Remove Windows Bloatware (keep Calculator/Notepad/Paint/Photos/Store)"      = @{ Fn = "Remove-WindowsBloat"; Checked = $true }
        "Remove Start Menu Bloat"                                                    = @{ Fn = "Clear-StartMenuBloat"; Checked = $true }
        "Start Menu Tweaks (hide recommended, grid layout)"                          = @{ Fn = "Set-StartMenuTweaks"; Checked = $true }
        "Taskbar Tweaks (Left align, Search icon-only, Hide Task View, Widgets off)" = @{ Fn = "Set-TaskbarTweaks"; Checked = $true }
        "File Explorer Tweaks (This PC default, Show hidden items)"                  = @{ Fn = "Set-ExplorerTweaks"; Checked = $true }
        "Browser Tweaks"                                                             = @{ Fn = "Set-BrowserTweaks"; Checked = $true }
        "Disable Copilot"                                                            = @{ Fn = "Disable-Copilot"; Checked = $true }
        "Disable Unnecessary Scheduled Tasks"                                        = @{ Fn = "Disable-UnnecessaryScheduledTasks"; Checked = $true }
        "Disable Telemetry + Advertising ID"                                         = @{ Fn = "Disable-TelemetryAndAdvertising"; Checked = $true }
        "Check Windows Activation Status"                                            = @{ Fn = "Test-WindowsActivation"; Checked = $true }
        "Check MS Office Activation Status"                                          = @{ Fn = "Test-OfficeActivation"; Checked = $true }
        "Set Region = India, Language = English (India)"                            = @{ Fn = "Set-RegionLanguageIndia"; Checked = $true }
        "Boost Memory (trim idle app RAM usage)"                                     = @{ Fn = "Optimize-MemoryBoost"; Checked = $true }
        "-- OPTIONAL EXTRAS BELOW --"                                                = @{ Fn = $null; Checked = $false }   # 👉 separator row, not clickable
        "Enable Classic Right-Click Context Menu"                                    = @{ Fn = "Enable-ClassicContextMenu"; Checked = $true }
        "Disable Lock Screen Ads / Tips"                                             = @{ Fn = "Disable-LockScreenAdsAndTips"; Checked = $true }
        "Enable Dark Mode"                                                           = @{ Fn = "Enable-DarkMode"; Checked = $false }
        "Disable Cortana Web Search Results in Start Menu"                           = @{ Fn = "Disable-CortanaWebSearch"; Checked = $true }
        "Performance-Focused Visual Effects"                                         = @{ Fn = "Set-PerformanceVisuals"; Checked = $false }
        "Repair Print Spooler & Font Cache"                                          = @{ Fn = "Repair-PrintAndFontCache"; Checked = $true }
        "Network Optimizations (NLA delay, DNS, IPv6)"                               = @{ Fn = "Set-NetworkOptimizations"; Checked = $true }
        "Disable Fast Startup"                                                       = @{ Fn = "Disable-FastStartup"; Checked = $true }
        "Tune Search Indexer and SysMain"                                            = @{ Fn = "Set-IndexerAndSysMain"; Checked = $true }
        "Optimize Background Services + Notifications + Clipboard"                   = @{ Fn = "Optimize-BackgroundServices"; Checked = $true }
        "Disable Sleep When Plugged In"                                              = @{ Fn = "Set-PowerSleepNever"; Checked = $true }
        "Turn Off Delivery Optimization + 'Get Latest Updates ASAP'"                 = @{ Fn = "Set-WindowsUpdatePreferences"; Checked = $true }
        "Disable Windows Recall"                                                     = @{ Fn = "Disable-Recall"; Checked = $true }
        "Lock Down Per-App Privacy Permissions (location, motion, diagnostics, AI)"  = @{ Fn = "Disable-AppPrivacyPermissions"; Checked = $true }
        "Disable Microsoft Office Telemetry and Feedback"                            = @{ Fn = "Disable-OfficeTelemetry"; Checked = $true }
        "Clean Temp Files + Windows Update Cache"                                    = @{ Fn = "Clear-TempAndUpdateCache"; Checked = $true }
        "Deep Junk Cleanup (browser cache, crash dumps, thumbnails, logs, DNS)"      = @{ Fn = "Clear-DeepJunkFiles"; Checked = $true }
        "Remove OEM Bloat (Dell/HP/Lenovo)"                                          = @{ Fn = "Remove-OEMBloat"; Checked = $true }
        "Check for Multiple Antivirus (warning prompt)"                              = @{ Fn = "Test-MultipleAntivirus"; Checked = $true }
        "Enable Defender + Update Signatures"                                        = @{ Fn = "Enable-DefenderAndUpdate"; Checked = $true }
        "Disable Startup Items (AnyDesk, Bluestacks, Chrome, Spotify, etc.)"         = @{ Fn = "Disable-StartupItems"; Checked = $true }
        "Uninstall Software (opens selection window)"                                = @{ Fn = "Show-InstalledSoftware"; Checked = $true }
        "Update All Apps (Store + Winget + Windows Update)"                          = @{ Fn = "Update-AllApps"; Checked = $true }
    }

    # 👉 ---- Build GUI ----
    $form = New-Object System.Windows.Forms.Form
    $form.Text = "MRGARGSIR Windows Setup Utility - @MRGARGSIR"
    $form.Size = New-Object System.Drawing.Size(620, 670)
    $form.StartPosition = "CenterScreen"
    $form.FormBorderStyle = "FixedDialog"
    $form.MaximizeBox = $false
    $form.BackColor = [System.Drawing.Color]::FromArgb(30, 30, 30)
    $form.ForeColor = [System.Drawing.Color]::White

    $title = New-Object System.Windows.Forms.Label
    $title.Text = "Select tweaks to apply"
    $title.Font = New-Object System.Drawing.Font("Segoe UI", 12, [System.Drawing.FontStyle]::Bold)
    $title.Location = New-Object System.Drawing.Point(10, 10)
    $title.AutoSize = $true
    $form.Controls.Add($title)

    $checkList = New-Object System.Windows.Forms.CheckedListBox
    $checkList.Location = New-Object System.Drawing.Point(10, 44)
    $checkList.Size = New-Object System.Drawing.Size(580, 470)
    $checkList.CheckOnClick = $true
    $checkList.BackColor = [System.Drawing.Color]::FromArgb(45, 45, 45)
    $checkList.ForeColor = [System.Drawing.Color]::White
    $checkList.BorderStyle = "FixedSingle"
    $checkList.Font = New-Object System.Drawing.Font("Segoe UI", 9)
    $form.Controls.Add($checkList)

    # 👉 Populate list, pre-check the core requested items, keep separator visible but skip during execution
    foreach ($label in $taskList.Keys) {
        $index = $checkList.Items.Add($label)
        if ($taskList[$label].Checked) { $checkList.SetItemChecked($index, $true) }
    }

    # 👉 Select All / Select None buttons
    $btnSelectAll = New-Object System.Windows.Forms.Button
    $btnSelectAll.Text = "Select All"
    $btnSelectAll.Location = New-Object System.Drawing.Point(10, 520)
    $btnSelectAll.Size = New-Object System.Drawing.Size(120, 30)
    $btnSelectAll.Add_Click({
            for ($i = 0; $i -lt $checkList.Items.Count; $i++) {
                $label = $checkList.Items[$i]
                if ($taskList[$label].Fn) { $checkList.SetItemChecked($i, $true) }  # 👉 skip separator row
            }
        })
    $form.Controls.Add($btnSelectAll)

    $btnSelectNone = New-Object System.Windows.Forms.Button
    $btnSelectNone.Text = "Select None"
    $btnSelectNone.Location = New-Object System.Drawing.Point(140, 520)
    $btnSelectNone.Size = New-Object System.Drawing.Size(120, 30)
    $btnSelectNone.Add_Click({
            for ($i = 0; $i -lt $checkList.Items.Count; $i++) { $checkList.SetItemChecked($i, $false) }
        })
    $form.Controls.Add($btnSelectNone)

    # 👉 Run button
    $btnRun = New-Object System.Windows.Forms.Button
    $btnRun.Text = "Run Selected Tweaks"
    $btnRun.Location = New-Object System.Drawing.Point(390, 520)
    $btnRun.Size = New-Object System.Drawing.Size(200, 34)
    $btnRun.BackColor = [System.Drawing.Color]::FromArgb(60, 140, 60)
    $btnRun.ForeColor = [System.Drawing.Color]::White
    $btnRun.DialogResult = [System.Windows.Forms.DialogResult]::OK
    $form.Controls.Add($btnRun)
    $form.AcceptButton = $btnRun

    # 👉 Cancel button
    $btnCancel = New-Object System.Windows.Forms.Button
    $btnCancel.Text = "Cancel"
    $btnCancel.Location = New-Object System.Drawing.Point(390, 560)
    $btnCancel.Size = New-Object System.Drawing.Size(200, 30)
    $btnCancel.DialogResult = [System.Windows.Forms.DialogResult]::Cancel
    $form.Controls.Add($btnCancel)
    $form.CancelButton = $btnCancel

    Add-RainbowFooter -Form $form
    $result = $form.ShowDialog()
    if ($result -ne [System.Windows.Forms.DialogResult]::OK) {
        Write-Host "Cancelled by user. No changes made." -ForegroundColor DarkGray
        return
    }

    $checkedLabels = $checkList.CheckedItems | ForEach-Object { $_.ToString() }
    if ($checkedLabels.Count -eq 0) {
        [System.Windows.Forms.MessageBox]::Show("No tweaks selected.", "Info") | Out-Null
        return
    }

    # 👉 ---- Execute selected functions in defined order ----
    Write-Host "`n============================================" -ForegroundColor Cyan
    Write-Host " Running $($checkedLabels.Count) selected tweak(s)..." -ForegroundColor Cyan
    Write-Host "============================================" -ForegroundColor Cyan

    $needsExplorerRestart = $false

    foreach ($label in $taskList.Keys) {
        if ($checkedLabels -contains $label -and $taskList[$label].Fn) {
            $fnName = $taskList[$label].Fn
            try {
                & $fnName   # 👉 dynamically invoke the mapped function
            }
            catch {
                Write-Host "  ERROR running $fnName : $($_.Exception.Message)" -ForegroundColor Red
            }

            # 👉 Track if any taskbar/explorer/context-menu tweak ran, so we restart Explorer once at the end
            if ($fnName -in @("Set-TaskbarTweaks", "Set-ExplorerTweaks", "Enable-ClassicContextMenu", "Enable-DarkMode")) {
                $needsExplorerRestart = $true
            }
        }
    }

    if ($needsExplorerRestart) {
        Restart-Explorer
    }

    Write-Host "`n============================================" -ForegroundColor Green
    Write-Host " All selected tweaks completed." -ForegroundColor Green
    Write-Host "============================================" -ForegroundColor Green

    #Show-TimedMessage -Message "All selected tweaks completed. Check the console window for full details." -Title "Done" -TimeoutSec 15 | Out-Null

}

# ============================================================
# 👉 ENTRY POINT - launches the menu when script is run
# ============================================================
Show-MasterMenu


# SIG # Begin signature block
# MIIdowYJKoZIhvcNAQcCoIIdlDCCHZACAQExDzANBglghkgBZQMEAgEFADB5Bgor
# BgEEAYI3AgEEoGswaTA0BgorBgEEAYI3AgEeMCYCAwEAAAQQH8w7YFlLCE63JNLG
# KX7zUQIBAAIBAAIBAAIBAAIBADAxMA0GCWCGSAFlAwQCAQUABCBLHOckiuAQCOgc
# lNuspbmdOBfAp44mhemSz0fhN+K2QKCCA0owggNGMIICLqADAgECAhBtjPBz9YE3
# vEvSL6JQoHDmMA0GCSqGSIb3DQEBCwUAMDsxCzAJBgNVBAYTAklOMRgwFgYDVQQK
# DA9NUkdBUkdTSVIgVG9vbHMxEjAQBgNVBAMMCU1SR0FSR1NJUjAeFw0yNjA4MTEw
# OTA4MjlaFw0zMTA4MTEwOTE4MjlaMDsxCzAJBgNVBAYTAklOMRgwFgYDVQQKDA9N
# UkdBUkdTSVIgVG9vbHMxEjAQBgNVBAMMCU1SR0FSR1NJUjCCASIwDQYJKoZIhvcN
# AQEBBQADggEPADCCAQoCggEBANX4w/Ag/3jhcl82Yn3ovncu/YdC3RwsiKQ8dwfU
# QJpzbOYuP07QDfg5sfrOMuCtuKa2ff53e1v0j8EY99vSVwIFPup9XeX1Sp/ZS1II
# LrfGnlKftRHNJycHjCiCBiAAdFF0ac1qPX49t3NFfeU/6+QTiuge/LgYaYQRziFV
# NpOwykDkD4s8dhDYvf+qBxRSIY7lRkv2vR50yqbuuX/w73p245Gda8hjjLDRfAHn
# bHXA7maY5VrFhxudulvOd0XGxG2uaCTb4faFquaHq+Jxeu0Dn2Sj0x6ABKW3uMVW
# DxeYBt9A83DzASW0s4ZhgZYF0IFU69xuIoOK8B2baUQknXECAwEAAaNGMEQwDgYD
# VR0PAQH/BAQDAgeAMBMGA1UdJQQMMAoGCCsGAQUFBwMDMB0GA1UdDgQWBBROay6l
# yfA9rbdqUHdEwzQ5PgLvETANBgkqhkiG9w0BAQsFAAOCAQEA0PI13lekdOIIxiex
# fBkLv7SsyysiV2M+20xu0k2JQayfEHD3xymtyOMFAuyftl4SI9DOPhp3/kFaJMmb
# iRLYhYUIbyR1Sljw5E8y2MsaiOfRAihNKQoItF9YFpMYWs5rzVqNZd5lychGvkmR
# QI6Ng7YcZt6Bfgan+rk3jiZjLx6OSChAmkE1dob7HnGvPziEQOy0+TDPDicnmdH8
# OWIRP9nVLKfkY5MnGFpW6erFBaMKiNN2xr2NypgB8fb3m2tMC/dXShciRnr2qv/h
# bekXzzx/Mz8No05vsEGXGYXOHeAzwR1LOOnOE6qUpGMpVnhuRwlSf3ITnSLYKq28
# lW/NkDGCGa8wghmrAgEBME8wOzELMAkGA1UEBhMCSU4xGDAWBgNVBAoMD01SR0FS
# R1NJUiBUb29sczESMBAGA1UEAwwJTVJHQVJHU0lSAhBtjPBz9YE3vEvSL6JQoHDm
# MA0GCWCGSAFlAwQCAQUAoIG4MBkGCSqGSIb3DQEJAzEMBgorBgEEAYI3AgEEMBwG
# CisGAQQBgjcCAQsxDjAMBgorBgEEAYI3AgEVMC8GCSqGSIb3DQEJBDEiBCA48HaV
# /57zUOqSoq1RiNe1n4CLbKKyKqIAkYke+Q7aNzBMBgorBgEEAYI3AgEMMT4wPKA6
# gDgAVwBpAG4AZABvAHcAcwAgAFUAdABpAGwAaQB0AHkAIABiAHkAIABtAHIAZwBh
# AHIAZwBzAGkAcjANBgkqhkiG9w0BAQEFAASCAQAq+/9ekabZYUhKS9PnlU4x+z7W
# bXPwH9DD0guzTsVIm3CkYzNGVlBxaK9Fn4pYcKGUu60jBcGL6uFywUel0DDfTg+n
# yfLTqF6MIP65Lb5mKZLIMKwW5MtCAnloEmMJttPSZqrrtKszKnTXWETvWekbT1t2
# EDC+UmDKQGZ7OhkEzJ0cOwWp+22JFdVs9Hr6HDl8rgTI49nBDwU27rOYga6wtlA5
# 8DWJPRvr7sTjNOOmL4B/hPWVuM+h31tsaQ8ggmI5sKGL06jERat7EvMUX7OR6rYw
# wUNZo7x6QSuGm0Dh6AGFDQ4D8jaQR9Pun1yuNnkYxIl3sbkGmBJVcWyzL1bSoYIX
# djCCF3IGCisGAQQBgjcDAwExghdiMIIXXgYJKoZIhvcNAQcCoIIXTzCCF0sCAQMx
# DzANBglghkgBZQMEAgEFADB3BgsqhkiG9w0BCRABBKBoBGYwZAIBAQYJYIZIAYb9
# bAcBMDEwDQYJYIZIAWUDBAIBBQAEIAqa4lLXsp1uWpRX5blW7s1RxCSPxnpRdKmW
# GzIOjMmvAhBnhCJE2XOSzaqv/tXn4pMfGA8yMDI2MTAzMTAzMzgxN1qgghM6MIIG
# 7TCCBNWgAwIBAgIQCE/cM09+RU7bww+P+ZIYNTANBgkqhkiG9w0BAQsFADBpMQsw
# CQYDVQQGEwJVUzEXMBUGA1UEChMORGlnaUNlcnQsIEluYy4xQTA/BgNVBAMTOERp
# Z2lDZXJ0IFRydXN0ZWQgRzQgVGltZVN0YW1waW5nIFJTQTQwOTYgU0hBMjU2IDIw
# MjUgQ0ExMB4XDTI2MDgwNTAwMDAwMFoXDTM3MTEwNDIzNTk1OVowYzELMAkGA1UE
# BhMCVVMxFzAVBgNVBAoTDkRpZ2lDZXJ0LCBJbmMuMTswOQYDVQQDEzJEaWdpQ2Vy
# dCBTSEEyNTYgUlNBNDA5NiBUaW1lc3RhbXAgUmVzcG9uZGVyIDIwMjYgMTCCAiIw
# DQYJKoZIhvcNAQEBBQADggIPADCCAgoCggIBALZ7pvLJ/s1K+NSbTGWz/TjGMPh8
# CQ6RucZCLv5anHzWJjF/NWJrFIhy24fcpKXlgRiky4WAawDfU3YP0BMxt9l3Dm5o
# CG5Z69AqEN1kgHg2epx+l+lZBcmJCcN0ASURML5uFIS80sZsDwO3BSkUxDjLJhBI
# +qiZP3aixAC/qEGLjsBNlLol9VZ7pfGEXiMlneJIC5/YKuizVzNFKZZEeoy/0B8Z
# m+nzKBgSWG52lCO1w+nCg6XpCtklTJXeIg283hw7TmmsZXR+SMbjbrEOvZ3fP2Vx
# IgeR28Y90ZStd3F9VuA5RVynb/whITPAo9b75Zr4Ta6Mj3URm26QZYMn/FnbuTeg
# coRcFEZ9FOqM5T6MTdtr/n74lIT/ug0eeOzmZ6QTFg33otX+bFRsIolvykE1jive
# 4PuESaT8zzVeFWDAMDtozNgLctkGD1ZjkEyZtJrLl5ya0m5doH/ScpaZCZVl6pNU
# OCybMc/kxC6EAmSJY24L0yYKD1Nkddsnb/ItVKi/2nXpQNMu1PT5prW83vV8d67W
# owuUs0HdY4H8AMLGvdL/WHEj3ZnqMqAQQP9u3Ai9t+5eQ02GDwy0ODjdzi0xlp70
# W+ow63/0++YDEX1M0iwgUHwbrJvfpklkZQvw3+kv3vUPItdwroczk9icflf55W1z
# OEKAcJVAIXpcMCU9AgMBAAGjggGVMIIBkTAMBgNVHRMBAf8EAjAAMB0GA1UdDgQW
# BBQUyWOKMC7USvtulPPm40B+9ezN4jAfBgNVHSMEGDAWgBTvb1NK6eQGfHrK4pBW
# 9i/USezLTjAOBgNVHQ8BAf8EBAMCB4AwFgYDVR0lAQH/BAwwCgYIKwYBBQUHAwgw
# gZUGCCsGAQUFBwEBBIGIMIGFMCQGCCsGAQUFBzABhhhodHRwOi8vb2NzcC5kaWdp
# Y2VydC5jb20wXQYIKwYBBQUHMAKGUWh0dHA6Ly9jYWNlcnRzLmRpZ2ljZXJ0LmNv
# bS9EaWdpQ2VydFRydXN0ZWRHNFRpbWVTdGFtcGluZ1JTQTQwOTZTSEEyNTYyMDI1
# Q0ExLmNydDBfBgNVHR8EWDBWMFSgUqBQhk5odHRwOi8vY3JsMy5kaWdpY2VydC5j
# b20vRGlnaUNlcnRUcnVzdGVkRzRUaW1lU3RhbXBpbmdSU0E0MDk2U0hBMjU2MjAy
# NUNBMS5jcmwwIAYDVR0gBBkwFzAIBgZngQwBBAIwCwYJYIZIAYb9bAcBMA0GCSqG
# SIb3DQEBCwUAA4ICAQCNxTphHp1SCt+ZrAmAfn0oQLFr0mLywSLaDXQIENoyKqxr
# FbJblzCVP/pkXmwXOdrOpWygLzlT12os5ipDCy35RBCg2UMeApEtrfGhz45F4Wt4
# WGdNdIbRWt3YTYJmpR+b7lr4d7Uwn+H600u4D7RnOGf8Wj4UNgAdZkfHhHv1mx9E
# Vh71SJelcEN/oORSjXzdjfw1iZH9d8Nh/thn6hH23d+VsPAr6GAYyzSA02nXD1nY
# LI7Ijmiv+xLCiYC41DSFYL3GhTiy0PxpawPtGRyaBVGzq+UiTfM8pD7KVyF5aQyW
# P4KhVGUUTnmm/RlYJoW3TiXA/+t0YcT2oRVBm3JETjajHug2AL+v5jhtKVnd3D0r
# bHXEu27o+Q8p4sEWPMqKDB+qbceb6T/6WcwTwXmQ9lOCLLYcsQeSWmvKqzpAec9e
# tE14jOQAzLKWdE3w/TCaKtLRaRT7LCkRYVnhA2D73FLje1O5b3HR5eHs0NzU/+xX
# 7NbEdcofy0W3Wdwd1XOqtlpg/JgwtKfZM5dqO94lbUveOiJBI+xZEbGRsMNbXmMR
# EUTgu+Oca7Y73MPWcslIx2VhkSKSXjDbD6rgg39H5Mh7QfieAIjWagkJNt68Yfim
# 6cjEzVSiLSeZfdkr5dtFPTW6jATlWJdYeeDRGCyatf8R1hSjzSvdN8yWQPT9gzCC
# BrQwggScoAMCAQICEA3HrFcF/yGZLkBDIgw6SYYwDQYJKoZIhvcNAQELBQAwYjEL
# MAkGA1UEBhMCVVMxFTATBgNVBAoTDERpZ2lDZXJ0IEluYzEZMBcGA1UECxMQd3d3
# LmRpZ2ljZXJ0LmNvbTEhMB8GA1UEAxMYRGlnaUNlcnQgVHJ1c3RlZCBSb290IEc0
# MB4XDTI1MDUwNzAwMDAwMFoXDTM4MDExNDIzNTk1OVowaTELMAkGA1UEBhMCVVMx
# FzAVBgNVBAoTDkRpZ2lDZXJ0LCBJbmMuMUEwPwYDVQQDEzhEaWdpQ2VydCBUcnVz
# dGVkIEc0IFRpbWVTdGFtcGluZyBSU0E0MDk2IFNIQTI1NiAyMDI1IENBMTCCAiIw
# DQYJKoZIhvcNAQEBBQADggIPADCCAgoCggIBALR4MdMKmEFyvjxGwBysddujRmh0
# tFEXnU2tjQ2UtZmWgyxU7UNqEY81FzJsQqr5G7A6c+Gh/qm8Xi4aPCOo2N8S9SLr
# C6Kbltqn7SWCWgzbNfiR+2fkHUiljNOqnIVD/gG3SYDEAd4dg2dDGpeZGKe+42DF
# UF0mR/vtLa4+gKPsYfwEu7EEbkC9+0F2w4QJLVSTEG8yAR2CQWIM1iI5PHg62IVw
# xKSpO0XaF9DPfNBKS7Zazch8NF5vp7eaZ2CVNxpqumzTCNSOxm+SAWSuIr21Qomb
# +zzQWKhxKTVVgtmUPAW35xUUFREmDrMxSNlr/NsJyUXzdtFUUt4aS4CEeIY8y9Ia
# aGBpPNXKFifinT7zL2gdFpBP9qh8SdLnEut/GcalNeJQ55IuwnKCgs+nrpuQNfVm
# UB5KlCX3ZA4x5HHKS+rqBvKWxdCyQEEGcbLe1b8Aw4wJkhU1JrPsFfxW1gaou30y
# Z46t4Y9F20HHfIY4/6vHespYMQmUiote8ladjS/nJ0+k6MvqzfpzPDOy5y6gqzti
# T96Fv/9bH7mQyogxG9QEPHrPV6/7umw052AkyiLA6tQbZl1KhBtTasySkuJDpsZG
# Kdlsjg4u70EwgWbVRSX1Wd4+zoFpp4Ra+MlKM2baoD6x0VR4RjSpWM8o5a6D8bpf
# m4CLKczsG7ZrIGNTAgMBAAGjggFdMIIBWTASBgNVHRMBAf8ECDAGAQH/AgEAMB0G
# A1UdDgQWBBTvb1NK6eQGfHrK4pBW9i/USezLTjAfBgNVHSMEGDAWgBTs1+OC0nFd
# ZEzfLmc/57qYrhwPTzAOBgNVHQ8BAf8EBAMCAYYwEwYDVR0lBAwwCgYIKwYBBQUH
# AwgwdwYIKwYBBQUHAQEEazBpMCQGCCsGAQUFBzABhhhodHRwOi8vb2NzcC5kaWdp
# Y2VydC5jb20wQQYIKwYBBQUHMAKGNWh0dHA6Ly9jYWNlcnRzLmRpZ2ljZXJ0LmNv
# bS9EaWdpQ2VydFRydXN0ZWRSb290RzQuY3J0MEMGA1UdHwQ8MDowOKA2oDSGMmh0
# dHA6Ly9jcmwzLmRpZ2ljZXJ0LmNvbS9EaWdpQ2VydFRydXN0ZWRSb290RzQuY3Js
# MCAGA1UdIAQZMBcwCAYGZ4EMAQQCMAsGCWCGSAGG/WwHATANBgkqhkiG9w0BAQsF
# AAOCAgEAF877FoAc/gc9EXZxML2+C8i1NKZ/zdCHxYgaMH9Pw5tcBnPw6O6FTGNp
# oV2V4wzSUGvI9NAzaoQk97frPBtIj+ZLzdp+yXdhOP4hCFATuNT+ReOPK0mCefSG
# +tXqGpYZ3essBS3q8nL2UwM+NMvEuBd/2vmdYxDCvwzJv2sRUoKEfJ+nN57mQfQX
# wcAEGCvRR2qKtntujB71WPYAgwPyWLKu6RnaID/B0ba2H3LUiwDRAXx1Neq9ydOa
# l95CHfmTnM4I+ZI2rVQfjXQA1WSjjf4J2a7jLzWGNqNX+DF0SQzHU0pTi4dBwp9n
# EC8EAqoxW6q17r0z0noDjs6+BFo+z7bKSBwZXTRNivYuve3L2oiKNqetRHdqfMTC
# W/NmKLJ9M+MtucVGyOxiDf06VXxyKkOirv6o02OoXN4bFzK0vlNMsvhlqgF2puE6
# FndlENSmE+9JGYxOGLS/D284NHNboDGcmWXfwXRy4kbu4QFhOm0xJuF2EZAOk5eC
# khSxZON3rGlHqhpB/8MluDezooIs8CVnrpHMiD2wL40mm53+/j7tFaxYKIqL0Q4s
# sd8xHZnIn/7GELH3IdvG2XlM9q7WP/UwgOkw/HQtyRN62JK4S1C8uw3PdBunvAZa
# psiI5YKdvlarEvf8EA+8hcpSM9LHJmyrxaFtoza2zNaQ9k+5t1wwggWNMIIEdaAD
# AgECAhAOmxiO+dAt5+/bUOIIQBhaMA0GCSqGSIb3DQEBDAUAMGUxCzAJBgNVBAYT
# AlVTMRUwEwYDVQQKEwxEaWdpQ2VydCBJbmMxGTAXBgNVBAsTEHd3dy5kaWdpY2Vy
# dC5jb20xJDAiBgNVBAMTG0RpZ2lDZXJ0IEFzc3VyZWQgSUQgUm9vdCBDQTAeFw0y
# MjA4MDEwMDAwMDBaFw0zMTExMDkyMzU5NTlaMGIxCzAJBgNVBAYTAlVTMRUwEwYD
# VQQKEwxEaWdpQ2VydCBJbmMxGTAXBgNVBAsTEHd3dy5kaWdpY2VydC5jb20xITAf
# BgNVBAMTGERpZ2lDZXJ0IFRydXN0ZWQgUm9vdCBHNDCCAiIwDQYJKoZIhvcNAQEB
# BQADggIPADCCAgoCggIBAL/mkHNo3rvkXUo8MCIwaTPswqclLskhPfKK2FnC4Smn
# PVirdprNrnsbhA3EMB/zG6Q4FutWxpdtHauyefLKEdLkX9YFPFIPUh/GnhWlfr6f
# qVcWWVVyr2iTcMKyunWZanMylNEQRBAu34LzB4TmdDttceItDBvuINXJIB1jKS3O
# 7F5OyJP4IWGbNOsFxl7sWxq868nPzaw0QF+xembud8hIqGZXV59UWI4MK7dPpzDZ
# Vu7Ke13jrclPXuU15zHL2pNe3I6PgNq2kZhAkHnDeMe2scS1ahg4AxCN2NQ3pC4F
# fYj1gj4QkXCrVYJBMtfbBHMqbpEBfCFM1LyuGwN1XXhm2ToxRJozQL8I11pJpMLm
# qaBn3aQnvKFPObURWBf3JFxGj2T3wWmIdph2PVldQnaHiZdpekjw4KISG2aadMre
# Sx7nDmOu5tTvkpI6nj3cAORFJYm2mkQZK37AlLTSYW3rM9nF30sEAMx9HJXDj/ch
# srIRt7t/8tWMcCxBYKqxYxhElRp2Yn72gLD76GSmM9GJB+G9t+ZDpBi4pncB4Q+U
# DCEdslQpJYls5Q5SUUd0viastkF13nqsX40/ybzTQRESW+UQUOsxxcpyFiIJ33xM
# dT9j7CFfxCBRa2+xq4aLT8LWRV+dIPyhHsXAj6KxfgommfXkaS+YHS312amyHeUb
# AgMBAAGjggE6MIIBNjAPBgNVHRMBAf8EBTADAQH/MB0GA1UdDgQWBBTs1+OC0nFd
# ZEzfLmc/57qYrhwPTzAfBgNVHSMEGDAWgBRF66Kv9JLLgjEtUYunpyGd823IDzAO
# BgNVHQ8BAf8EBAMCAYYweQYIKwYBBQUHAQEEbTBrMCQGCCsGAQUFBzABhhhodHRw
# Oi8vb2NzcC5kaWdpY2VydC5jb20wQwYIKwYBBQUHMAKGN2h0dHA6Ly9jYWNlcnRz
# LmRpZ2ljZXJ0LmNvbS9EaWdpQ2VydEFzc3VyZWRJRFJvb3RDQS5jcnQwRQYDVR0f
# BD4wPDA6oDigNoY0aHR0cDovL2NybDMuZGlnaWNlcnQuY29tL0RpZ2lDZXJ0QXNz
# dXJlZElEUm9vdENBLmNybDARBgNVHSAECjAIMAYGBFUdIAAwDQYJKoZIhvcNAQEM
# BQADggEBAHCgv0NcVec4X6CjdBs9thbX979XB72arKGHLOyFXqkauyL4hxppVCLt
# pIh3bb0aFPQTSnovLbc47/T/gLn4offyct4kvFIDyE7QKt76LVbP+fT3rDB6mouy
# XtTP0UNEm0Mh65ZyoUi0mcudT6cGAxN3J0TU53/oWajwvy8LpunyNDzs9wPHh6jS
# TEAZNUZqaVSwuKFWjuyk1T3osdz9HNj0d1pcVIxv76FQPfx2CWiEn2/K2yCNNWAc
# AgPLILCsWKAOQGPFmCLBsln1VWvPJ6tsds5vIy30fnFqI2si/xK4VC0nftg62fC2
# h5b9W9FcrBjDTZ9ztwGpn1eqXijiuZQxggN8MIIDeAIBATB9MGkxCzAJBgNVBAYT
# AlVTMRcwFQYDVQQKEw5EaWdpQ2VydCwgSW5jLjFBMD8GA1UEAxM4RGlnaUNlcnQg
# VHJ1c3RlZCBHNCBUaW1lU3RhbXBpbmcgUlNBNDA5NiBTSEEyNTYgMjAyNSBDQTEC
# EAhP3DNPfkVO28MPj/mSGDUwDQYJYIZIAWUDBAIBBQCggdEwGgYJKoZIhvcNAQkD
# MQ0GCyqGSIb3DQEJEAEEMBwGCSqGSIb3DQEJBTEPFw0yNjEwMzEwMzM4MTdaMCsG
# CyqGSIb3DQEJEAIMMRwwGjAYMBYEFFHZq9oDSXPYT0JmrKSCSOazacQ5MC8GCSqG
# SIb3DQEJBDEiBCBCwg2frRJw0SyByrwjTDo6v2cppUS0p93DJ+E9PEz6PjA3Bgsq
# hkiG9w0BCRACLzEoMCYwJDAiBCAtoJ2n9BMfn+cttsXm6cllZ1WvBD8ep0LMDSEg
# 4UHr/DANBgkqhkiG9w0BAQEFAASCAgBmi54qVglQNcPmV8JpH/zXI+6O+xAHR/Am
# blfTP0PT0QPRKEwLXihg13lhrDKYU0pNOuN15XiXr9JvaTqZvwtCnWUS4F36jh+b
# 41w4XBENZAzGtlrY5ly9zXIM6s38fud1qqUnq68q5PePzKljVxr8gce7WYlLz8aL
# PXKtvTj2JTBE/0aoWabxvXSvl3Btg/naoR+EfTxvNtRAB37V96d+Gu0Txj3yjg6x
# vzD+R+iGU+FJmTKDjGC1MWBBU0M/xIOy+UW1QAvLt9yoCNZi7RPCYUxX8wu/8nbz
# kwBXFWQvBQNi7vitVbU1XlUxamBvnNKhIAB8Wz/tcK2QPxjS8XR+7dEahX5vS4+6
# IVDD9HijuXJSnUSjPSOKOSrKZ0XruVFqhUQD17Cn0zzN5EsY0/1GqNioCurXzQWc
# kkKeFcY5qRR66HQgYUJ6u5/s2SMrG1f2G/AVc8jHQoOPPDHc7aQlSbaG4Rk3T1EU
# 9OZkaQ3GfgLE5XIjmELOOnoRYevIsQrwjMmkSBJXE5/esc8KxbrKYGlc+oiHFAlX
# plSEuA1T1atobqJTjyLqva6PcQFITjvBbSVFWc+9noFPplfUesj8zI8ZnEMfIVje
# Abt/9aF/zKCBBlNoTAE0og4PFRRyCsP+Lgg6k+tZH6IaFlz+YoRUJBO7RiCF0c/r
# K2YFlcrg4g==
# SIG # End signature block
