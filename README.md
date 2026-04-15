# Fix: VirtualBox "Can't open machine" E_INVALIDARG (0x80070057) Error

> **Root cause:** The VM folder was renamed/moved and the `.vbox` config file had stale paths, wrong VDI filename, and UUID conflicts with already-registered media.

---

## Prerequisites

- Open **PowerShell as Administrator**
  - Press `Win + S` → search "PowerShell" → right-click → **Run as administrator**

---

## Step 1 — Find your `.vbox` file

In File Explorer, search for your `*.vbox` file and note the exact folder path.

> In this example the folder was: `C:\Users\user\VirtualBox VMs\vicoo.vbox.broken\`

---

## Step 2 — Fix the hard disk filename inside the `.vbox` file

The `.vbox` file may reference the wrong `.vdi` filename. Use PowerShell to correct it:

```powershell
(Get-Content 'C:\PATH\TO\vicoo (2).vbox') -replace 'vicoo.vdi','vicoo Beta.vdi' | Set-Content 'C:\PATH\TO\vicoo (2).vbox'
```

> Replace `vicoo.vdi` with whatever wrong name is in your file, and `vicoo Beta.vdi` with the actual `.vdi` filename in your folder.

---

## Step 3 — Reset the VDI UUID

The virtual disk UUID may conflict with already-registered media. Reset it:

```powershell
& "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" internalcommands sethduuid "C:\PATH\TO\vicoo Beta.vdi"
```

**Note the new UUID** printed in the output — you will need it in the next step.

---

## Step 4 — Update the UUID inside the `.vbox` file

Replace the old UUID with the new one from Step 3 (it updates both the `HardDisk` and `Image` entries):

```powershell
(Get-Content 'C:\PATH\TO\vicoo (2).vbox') -replace 'OLD-UUID','NEW-UUID' | Set-Content 'C:\PATH\TO\vicoo (2).vbox'
```

---

## Step 5 — Remove conflicting DVD image entry

Check the VirtualBox log to find the conflicting UUID:

```
C:\Users\<username>\.VirtualBox\VBoxSVC.log
```

Look for a line like:
```
Cannot register the DVD image '...' {UUID} because a CD/DVD image with UUID {OTHER-UUID} already exists
```

Then remove the conflicting entry from your `.vbox` file:

```powershell
(Get-Content 'C:\PATH\TO\vicoo (2).vbox') -replace '<Image uuid="\{CONFLICTING-UUID\}" location="C:/Program Files/Oracle/VirtualBox/VBoxGuestAdditions.iso"/>','' | Set-Content 'C:\PATH\TO\vicoo (2).vbox'
```

---

## Step 6 — Register the VM

```powershell
& "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" registervm "C:\PATH\TO\vicoo (2).vbox"
```

**No output = success!** Open VirtualBox and your VM should now appear in the list.

---

## Tips

- If you still get `E_INVALIDARG`, open `VBoxSVC.log` and search for `ERROR` to find the exact conflict.
- If the VM UUID conflicts with an existing VM, change the `<Machine uuid="...">` value in the `.vbox` file to a new UUID like `{11111111-2222-3333-4444-555555555555}`.
- Always run PowerShell as Administrator when using `VBoxManage.exe`.
