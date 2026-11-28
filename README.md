# agent-pipeline — `ap`

Trang cài đặt `ap` — app một-máy của agent-pipeline. Mỗi GitHub Release ở repo này đính kèm đúng một **release artifact** — zip chứa đúng một file `ap.exe` của một phiên bản. Máy đích không cần checkout: cài xong là `ap <lệnh>` chạy CLI headless. Gọi `ap` không tham số trên console mà cả stdout lẫn stdin là TTY mở TUI quan sát bố cục Master–Detail (ADR 0087). Console thiếu một kênh TTY in usage. Cài ap là dán một khối PowerShell: tải bản mới nhất, giải nén vào **install directory** cố định, ghi user PATH. Không cần quyền admin, không cần token, không cần `gh`.

## Điều kiện tiên quyết

Windows + `pwsh` 7 + `gh` + `git` + agent CLI (`omp` mặc định, hoặc `agy`) + Orca (host của mọi run window). ap không cross-platform. Cài xong chạy `ap doctor` để máy tự khai còn thiếu gì.

## Cài đặt

Mở PowerShell (Windows PowerShell 5.1 hoặc `pwsh` 7 đều được) rồi dán nguyên khối này:

```powershell
# Cài ap: tải release artifact mới nhất của distributions repo, giải nén vào install directory, ghi user PATH.
$repo    = 'ChauThan/agent-pipeline-distributions'
$install = Join-Path $env:LOCALAPPDATA 'Programs\ap'

$release = (Invoke-WebRequest -UseBasicParsing "https://api.github.com/repos/$repo/releases/latest" -Headers @{ 'User-Agent' = 'ap-install' }).Content | ConvertFrom-Json
$asset   = $release.assets | Where-Object { $_.name -like 'ap-*-win-x64.zip' } | Select-Object -First 1
if (-not $asset) { throw "Release $($release.tag_name) không có asset ap-*-win-x64.zip" }

New-Item -ItemType Directory -Force -Path $install | Out-Null
$zip = Join-Path $env:TEMP $asset.name
Invoke-WebRequest -UseBasicParsing $asset.browser_download_url -OutFile $zip
Expand-Archive -Path $zip -DestinationPath $install -Force
Remove-Item $zip -Force

$userPath = [Environment]::GetEnvironmentVariable('Path', 'User')
if (($userPath -split ';') -notcontains $install) {
    $newPath = if ($userPath) { $userPath.TrimEnd(';') + ';' + $install } else { $install }
    [Environment]::SetEnvironmentVariable('Path', $newPath, 'User')
}

Write-Host "Đã cài ap vào $install. Mở terminal mới rồi chạy: ap doctor"
```

Install snippet làm bốn việc: hỏi release mới nhất của `ChauThan/agent-pipeline-distributions` qua GitHub API công khai (ẩn danh), tải asset `ap-*-win-x64.zip`, giải nén đè vào install directory `%LOCALAPPDATA%\Programs\ap` (tạo nếu thiếu), rồi thêm install directory vào user PATH nếu chưa có. Thuần PowerShell (`Invoke-WebRequest` + `Expand-Archive` + `[Environment]::SetEnvironmentVariable`), không auth, không `gh`, không admin. Lần đầu chạy có thể bị SmartScreen chặn — xem mục dưới.

Mọi thứ sống theo từng người dùng: `ap` nằm dưới `%LOCALAPPDATA%`, vùng data nằm trong `AP_HOME`, không đụng gì cần quyền admin.

## Lệnh doctor

Mở một terminal **mới** (PATH chỉ đổi cho tiến trình khởi động sau), rồi chạy:

```
ap doctor
```

`ap doctor` kiểm `gh`, `git`, `pwsh`, Orca host, PATH của install directory, mục logon của nhà và các agent CLI cấu hình ở tầng máy. Lệnh in từng mục bắt buộc là `OK` hoặc `THIẾU` kèm gợi ý khắc phục. Agent CLI không bắt buộc theo cấu hình máy chỉ in dòng thông tin. Dòng thông tin đó không đổi exit code. Mục logon THIẾU đếm vào exit code khi daemon bật. Khi daemon tắt hoặc exe đang chạy là bản dev, dòng ấy chỉ là thông tin. Sửa hết `THIẾU` trước khi chạy issue đầu tiên. `ap version` in phiên bản ap đang chạy khi cần đối chiếu.

## SmartScreen — exe chưa ký

ap chưa ký số, nên lần đầu chạy `ap.exe` Windows có thể hiện hộp thoại "Windows protected your PC" với nhà phát hành "Unknown publisher". Đây là cảnh báo trên file tải về, không phải virus. Bốn cách bỏ:

1. Ngay ở hộp thoại: bấm "More info" rồi "Run anyway".
2. Bỏ mark ở chính file zip **trước khi giải nén**: chuột phải file `ap-<version>-win-x64.zip` vừa tải → Properties → tab General → tích "Unblock" → OK, rồi mới giải nén. Cách này sạch mark ngay từ file nguồn.
3. Bỏ mark sau khi cài: chuột phải `ap.exe` → Properties → tab General → tích "Unblock" → OK.
4. Nếu Windows từ chối chạy app ngoài Microsoft Store: Settings → Apps → Advanced app settings → "Choose where to get apps" → Anywhere.

## Nâng cấp

```
ap upgrade
```

`ap upgrade` hỏi release artifact mới nhất rồi thay nội dung install directory (rename dance xử lý exe đang chạy). Đã là bản mới nhất thì no-op thành công. Lượt nâng cấp không cờ chạy trọn trong process. Nó ghi `maintenance-flag.json` trong `AP_HOME` — file state duy nhất lượt ghi ở đó. Nó chờ hai Runner đỗ ở ranh giới pha (trần 12 giờ). Sau khi thay nội dung install directory, nó bỏ cờ rồi mở lại hai Runner từ exe mới. Bước mở lại ghi Claim và Runner log. Global queue, merge queue và danh sách repo registration không bị đụng. Contract giữ nguyên. Sau khi cài, ap còn tự chạy update check tối đa một lần mỗi ngày và in đúng một dòng nhắc khi có bản mới.

## Tải bản cũ thủ công

Trang Releases: <https://github.com/ChauThan/agent-pipeline-distributions/releases> — chọn một release cũ hơn, tải `ap-<version>-win-x64.zip`, rồi giải nén đè vào install directory:

```powershell
Expand-Archive -Path .\ap-<version>-win-x64.zip -DestinationPath (Join-Path $env:LOCALAPPDATA 'Programs\ap') -Force
```

Đường này để tự hạ chân khi bản mới hỏng, không cần `gh` lẫn token.
