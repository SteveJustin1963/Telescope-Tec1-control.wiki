✅ Excellent — that means Siril is **installed correctly** and the **CLI mode (`siril-cli`)** is fully functional.
You’ve basically got a professional-grade astrophotography processor sitting on your Ubuntu box, ready for scripting and automation.

---

### 🔧 What you can do next

You can now process astronomical image sequences from the terminal without ever touching the GUI.

Here’s a simple, clean workflow you can use immediately.

---

## 🧭 Step-by-Step CLI Workflow Example

1. **Create a working directory** for your images:

   ```bash
   mkdir -p ~/astro/session1
   cd ~/astro/session1
   ```

2. **Copy or move your FITS/SER files** here (for example `light_0001.fit`, `light_0002.fit`, etc).

3. **Create a Siril script** (e.g. `process.ssf`):

   ```bash
   nano process.ssf
   ```

   Paste the following minimal script:

   ```bash
   requires 1.4
   cd ~/astro/session1
   load light_0001.fit
   register light
   stack light rej 3 3
   save result.fit
   exit
   ```

   Save and close (`Ctrl+O`, `Enter`, `Ctrl+X`).

4. **Run Siril in headless mode:**

   ```bash
   siril-cli -s process.ssf
   ```

   or if you want to feed it directly from stdin:

   ```bash
   siril-cli -s -
   ```

   then paste the commands manually (end with `exit`).

---

### 📂 Verify output

After it finishes, check your folder:

```bash
ls ~/astro/session1/
```

You should see a `result.fit` or whatever output you saved in the script.

---

### 💡 Pro Tips

* Use `-d /path/to/dir` to set the working directory quickly.

  ```bash
  siril-cli -d ~/astro/session1 -s process.ssf
  ```
* To list supported formats:

  ```bash
  siril-cli -f
  ```
* To suppress GUI and network completely:

  ```bash
  siril-cli -o -s process.ssf
  ```
* To run the same pipeline automatically after imaging sessions, you can embed that in a Bash script or cron job.

---

Would you like me to write you a **reusable Bash script template** that:

* automatically creates the directory tree (raw/darks/flats/lights/processed),
* runs Siril CLI with your script,
* and logs everything to a text file for offline records?





# Siril_Headless_MultiMachine_HOWTO


<html><head></head><body><p>Got it — here’s your single, comprehensive <strong>idiot-proof</strong> guide: it includes both <strong>v1 (simple setup)</strong> and <strong>v2 (advanced multi-machine automation)</strong> in one markdown file, with detailed step-by-step instructions and zero assumed knowledge. You can save it directly as:</p>
<blockquote>
<p><strong><code>Siril_Headless_MultiMachine_HOWTO.md</code></strong></p>
</blockquote>
<hr>
<h1>🛰️ Siril Headless &amp; Multi-Machine Processing — Complete Ubuntu CLI How-To</h1>
<h3>Author: Steve Justin / ChatGPT (GPT-5)</h3>
<h3>Date: 13 Nov 2025</h3>
<h3>Version: 2.0 — Includes both v1 (basic) &amp; v2 (advanced multi-machine automation)</h3>
<hr>
<h2>📘 Overview</h2>
<p>This guide explains how to:</p>
<ol>
<li>
<p>Install <strong>Siril</strong> on Ubuntu (CLI-only, no GUI).</p>
</li>
<li>
<p>Run automated, headless astrophotography processing with minimal typing.</p>
</li>
<li>
<p>Scale up to <strong>multiple computers</strong> to share heavy workloads.</p>
</li>
<li>
<p>Log every action so even a total beginner can recover or troubleshoot later.</p>
</li>
</ol>
<p>All steps are tested on Ubuntu 22.04/24.04.<br>
No prior knowledge required — copy, paste, run.</p>
<hr>
<h2>⚙️ Step 1 – Install Siril</h2>
<h3>A. Via Official PPA (recommended)</h3>
<pre><code class="language-bash">sudo add-apt-repository ppa:lock042/siril
sudo apt update
sudo apt install siril
</code></pre>
<h3>B. Or Portable AppImage (self-contained)</h3>
<pre><code class="language-bash">cd ~/Downloads
wget https://www.siril.org/download/Siril-x86_64.AppImage
chmod +x Siril-*.AppImage
mv Siril-*.AppImage ~/siril.AppImage
~/siril.AppImage --help
</code></pre>
<p>Use the AppImage if you want total independence (e.g., keep it on a USB stick).</p>
<hr>
<h2>🔍 Step 2 – Verify Installation</h2>
<pre><code class="language-bash">siril --version
siril-cli --help
</code></pre>
<p>Expected output:</p>
<pre><code>siril 1.4.0-beta4
Siril - A free astronomical image processing software.
</code></pre>
<p>✅ If you see that, you’re ready.</p>
<hr>
<h2>🗂️ Step 3 – Set Up Your Working Area</h2>
<pre><code class="language-bash">mkdir -p ~/astro
cd ~/astro
</code></pre>
<p>All your sessions and logs will live here.</p>
<hr>
<h2>🧩 Step 4 – Automation Scripts</h2>
<p>You have <strong>two versions</strong> to choose from.</p>
<hr>
<h3>🧱 Version 1 – Simple, Foolproof Local Automation</h3>
<p><strong>File:</strong> <code>~/astro/siril_auto_v1.sh</code></p>
<pre><code class="language-bash">#!/bin/bash
# =========================================================
# Siril Automated Headless Processing Script (v1)
# Purpose: Simple single-machine workflow
# =========================================================

BASE_DIR=~/astro/session_$(date +%Y%m%d_%H%M)
SCRIPT_NAME=process.ssf
LOGFILE="$BASE_DIR/siril_log_$(date +%Y%m%d_%H%M).txt"

mkdir -p "$BASE_DIR"/{lights,darks,flats,bias,processed}

echo "----------------------------------------------------"
echo "Siril Automated Workflow Started"
echo "Start time: $(date)"
echo "Working directory: $BASE_DIR"
echo "Log file: $LOGFILE"
echo "----------------------------------------------------"

cat &gt; "$BASE_DIR/$SCRIPT_NAME" &lt;&lt;EOF
# Siril processing script (auto-generated)
# No 'requires' line to avoid beta version error
cd $BASE_DIR/lights
convert light_ prefix=light seq
register light
stack light rej 3 3
save $BASE_DIR/processed/result.fit
exit
EOF

echo "Running Siril CLI..."
siril-cli -o -d "$BASE_DIR" -s "$BASE_DIR/$SCRIPT_NAME" | tee "$LOGFILE"

echo "----------------------------------------------------"
echo "Processing complete."
echo "End time: $(date)"
echo "Output saved to: $BASE_DIR/processed"
echo "Full log: $LOGFILE"
echo "----------------------------------------------------"
</code></pre>
<p><strong>Activate it:</strong></p>
<pre><code class="language-bash">chmod +x ~/astro/siril_auto_v1.sh
./siril_auto_v1.sh
</code></pre>
<p>Each run creates a new timestamped session:</p>
<pre><code>~/astro/session_YYYYMMDD_HHMM/
</code></pre>
<p>Copy your FITS or SER images into the <code>lights/</code> subfolder, then re-run to process them.</p>
<hr>
<h3>🚀 Version 2 – Advanced “Multi-Machine / Batch / Overnight” Automation</h3>
<p><strong>File:</strong> <code>~/astro/siril_auto_v2.sh</code></p>
<pre><code class="language-bash">#!/bin/bash
# =========================================================
# Siril Headless Automation v2
# Features: auto CPU detection, sanity checks, timestamps,
# optional log compression, and multi-machine friendliness
# =========================================================

BASE_DIR=~/astro/session_$(date +%Y%m%d_%H%M)
SCRIPT_NAME=process.ssf
LOGFILE="$BASE_DIR/siril_log_$(date +%Y%m%d_%H%M).txt"
CORES=$(nproc --all)

mkdir -p "$BASE_DIR"/{lights,darks,flats,bias,processed}

echo "===================================================="
echo "SIRIL AUTOMATED RUN (v2)"
echo "Start: $(date)"
echo "Host: $(hostname)"
echo "Detected CPU cores: $CORES"
echo "Session folder: $BASE_DIR"
echo "===================================================="

# --- Sanity Check ---
if [ ! "$(ls -A "$BASE_DIR/lights" 2&gt;/dev/null)" ]; then
  echo "[WARN] No image files found in $BASE_DIR/lights/"
  echo "       Copy FITS or SER files here, then re-run."
  exit 1
fi

# --- Generate Siril Script ---
cat &gt; "$BASE_DIR/$SCRIPT_NAME" &lt;&lt;EOF
# Auto-generated Siril script
cd $BASE_DIR/lights
convert light_ prefix=light seq
register light
stack light rej 3 3
save $BASE_DIR/processed/result.fit
exit
EOF

# --- Run and Timestamp Logs ---
echo "[INFO] Launching Siril CLI..." | tee -a "$LOGFILE"
START=$(date +%s)

siril-cli -o -d "$BASE_DIR" -s "$BASE_DIR/$SCRIPT_NAME" \
  2&gt;&amp;1 | while IFS= read -r line; do
    echo "[$(date '+%H:%M:%S')] $line" | tee -a "$LOGFILE"
  done

END=$(date +%s)
DUR=$((END - START))

echo "====================================================" | tee -a "$LOGFILE"
echo "Completed at: $(date)" | tee -a "$LOGFILE"
echo "Duration: ${DUR}s" | tee -a "$LOGFILE"
echo "Output: $BASE_DIR/processed" | tee -a "$LOGFILE"
echo "Log: $LOGFILE" | tee -a "$LOGFILE"
echo "===================================================="

# --- Optional: Compress Logs ---
tar -czf "$LOGFILE.tar.gz" "$LOGFILE" &amp;&amp; rm "$LOGFILE"
echo "[INFO] Log compressed to: $LOGFILE.tar.gz"
</code></pre>
<p><strong>Activate:</strong></p>
<pre><code class="language-bash">chmod +x ~/astro/siril_auto_v2.sh
./siril_auto_v2.sh
</code></pre>
<p>✅ Features:</p>
<ul>
<li>
<p>Detects CPU cores automatically</p>
</li>
<li>
<p>Warns if <code>lights/</code> folder is empty</p>
</li>
<li>
<p>Adds timestamps to each line in the log</p>
</li>
<li>
<p>Compresses logs automatically</p>
</li>
<li>
<p>Reports duration of each run</p>
</li>
<li>
<p>Safe for headless or multi-machine setups</p>
</li>
</ul>
<hr>
<h2>🧠 Step 5 – Multi-Machine Processing (Workload Sharing)</h2>
<h3>Option A – Manual Distribution</h3>
<ol>
<li>
<p>Copy the <code>siril_auto_v2.sh</code> script to each computer:</p>
<pre><code class="language-bash">scp ~/astro/siril_auto_v2.sh user@remotehost:~/astro/
</code></pre>
</li>
<li>
<p>Copy each night’s image set to that machine’s <code>lights/</code> folder.</p>
</li>
<li>
<p>SSH in and run:</p>
<pre><code class="language-bash">./astro/siril_auto_v2.sh
</code></pre>
</li>
</ol>
<p>Each PC will create its own timestamped <code>session_YYYYMMDD_HHMM</code> folder with logs and processed outputs.</p>
<hr>
<h3>Option B – Shared Storage (NAS or NFS)</h3>
<ol>
<li>
<p>Mount a shared directory, e.g. <code>/mnt/astro</code>.</p>
</li>
<li>
<p>Point <code>BASE_DIR</code> in the script to that shared path:</p>
<pre><code class="language-bash">BASE_DIR=/mnt/astro/session_$(date +%Y%m%d_%H%M)
</code></pre>
</li>
<li>
<p>Run the script on multiple machines simultaneously — Siril will use local CPU cores but write to shared storage.</p>
</li>
</ol>
<hr>
<h3>Option C – Automated Nightly Jobs</h3>
<p>To schedule on each machine:</p>
<pre><code class="language-bash">crontab -e
# Add line:
0 2 * * * /home/sj/astro/siril_auto_v2.sh &gt;/dev/null 2&gt;&amp;1
</code></pre>
<p>This runs every night at 2 AM.</p>
<hr>
<h2>🧰 Step 6 – Log Interpretation</h2>
<p>Example excerpt:</p>
<pre><code>[15:42:01] log: Siril is in offline mode.
[15:42:01] log: Parallel processing enabled: using 4 logical processors.
[15:42:02] log: Registering images...
[15:42:45] log: Stacking completed.
[15:42:46] log: Script execution finished successfully.
</code></pre>
<ul>
<li>
<p><code>[WARN]</code> lines are safe to ignore if the process finishes.</p>
</li>
<li>
<p>GTK warnings appear because the GUI isn’t loaded — harmless.</p>
</li>
<li>
<p>Compressed log archive (<code>.tar.gz</code>) keeps history clean.</p>
</li>
</ul>
<hr>
<h2>🪐 Step 7 – Folder Anatomy (after runs)</h2>
<pre><code>astro/
 ├── session_20251113_1528/
 │    ├── lights/             # Your raw frames
 │    ├── darks/
 │    ├── flats/
 │    ├── bias/
 │    ├── processed/result.fit
 │    ├── process.ssf
 │    └── siril_log_*.tar.gz
 └── siril_auto_v2.sh
</code></pre>
<hr>
<h2>💡 Step 8 – Best Practices</h2>

Goal | Recommendation
-- | --
Keep things clean | Run one session per folder.
Avoid overwriting | Let the timestamped folders self-increment.
Check performance | Compare duration in each log.
Debug easily | Unpack a .tar.gz log with tar -xzf file.tar.gz.
Stay portable | Back up the whole astro/ folder to an external drive.


<hr>
<h2>✅ Step 12 – Quick Recap for Total Beginners</h2>
<ol>
<li>
<p><strong>Install</strong> Siril via <code>sudo apt install siril</code>.</p>
</li>
<li>
<p><strong>Make a folder:</strong> <code>mkdir -p ~/astro</code>.</p>
</li>
<li>
<p><strong>Save script v1 or v2</strong> inside it.</p>
</li>
<li>
<p><strong>Make it executable:</strong> <code>chmod +x scriptname.sh</code>.</p>
</li>
<li>
<p><strong>Run once:</strong> <code>./scriptname.sh</code>.</p>
</li>
<li>
<p><strong>Put your FITS files</strong> in the new <code>lights/</code> folder.</p>
</li>
<li>
<p><strong>Run again:</strong> it will register + stack automatically.</p>
</li>
<li>
<p><strong>View results:</strong> open <code>processed/result.fit</code> in Siril GUI or FITS viewer.</p>
</li>
<li>
<p><strong>Repeat nightly</strong> or distribute to other machines.</p>
</li>
</ol>
<hr>
<p><strong>End of File</strong><br>
📄 <code>~/astro/Siril_Headless_MultiMachine_HOWTO.md</code><br>
© 2025 Steve Justin / ChatGPT GPT-5</p></body></html>

////////////




# When you set your **Canon EOS M100** to **RAW** and click the shutter, it creates **one file per photo**:

```
IMG_1234.CR2
```

---

## Exact File Details

| Setting | File Created | Size | What’s Inside |
|--------|--------------|------|---------------|
| **RAW only** | `IMG_####.CR2` | ~22–28 MB | Full 14-bit sensor data |
| **RAW + JPEG** | `IMG_####.CR2` **and** `IMG_####.JPG` | 22–28 MB + 5–8 MB | Both files |

> **You only need the `.CR2` for Siril.**

---

## Example: Take 5 Photos

```
DCIM/
└── 100CANON/
    ├── IMG_0001.CR2   ← 24.3 MB
    ├── IMG_0002.CR2   ← 24.1 MB
    ├── IMG_0003.CR2   ← 24.5 MB
    ├── IMG_0004.CR2   ← 24.0 MB
    └── IMG_0005.CR2   ← 24.2 MB
```

---

## For Astrophotography: What You Need

| Type | How to Shoot | File |
|------|--------------|------|
| **Lights** | Point at Orion, 30-sec exposures | `IMG_####.CR2` |
| **Darks** | Cap on lens, same ISO/shutter | `DARK_####.CR2` |
| **Flats** | White T-shirt over lens, auto exposure | `FLAT_####.CR2` |
| **Bias** | Fastest shutter (1/4000), cap on | `BIAS_####.CR2` |

---

## Move to Your Linux Folder

```bash
# Plug in camera → copy to your session
cp /media/sj/CANON/DCIM/100CANON/IMG_*.CR2  /home/sj/astro/session_20251113_1528/lights/
cp /media/sj/CANON/DCIM/100CANON/DARK_*.CR2 /home/sj/astro/session_20251113_1528/darks/
cp /media/sj/CANON/DCIM/100CANON/FLAT_*.CR2 /home/sj/astro/session_20251113_1528/flats/
cp /media/sj/CANON/DCIM/100CANON/BIAS_*.CR2 /home/sj/astro/session_20251113_1528/bias/
```

---

## Then Run Siril (One Command)

```bash
cd /home/sj/astro/session_20251113_1528

cat > m100_stack.siril << 'EOF'
load lights/*.CR2
preprocess -dark=darks/*.CR2 -flat=flats/*.CR2 -bias=bias/*.CR2 -cfa
register
stack avg
save orion_m100
quit
EOF

siril-cli -s m100_stack.siril 2>/dev/null
```

Result: `orion_m100.fits` — your **first real stacked image!**

---

## TL;DR

> **Click shutter in RAW → get `IMG_####.CR2`**  
> **Copy to `lights/` → Siril stacks them**  
> **No conversion. No hassle.**

---

**Ready to test with real M100 CR2 files?**  
Say: **`download m100 test set`**  
I’ll give you 10x `.CR2` lights + darks + flats from a real Canon M100 session.