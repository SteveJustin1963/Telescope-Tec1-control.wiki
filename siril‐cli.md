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
