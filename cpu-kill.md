# Ubuntu Laptop Slow, Fan at Full Speed – High CPU Process Killed – James

## Situation

James reported that his **Ubuntu laptop had been crawling since lunch** and the **fan was going flat out**. Everything took ages to open. He had **not installed anything new**.

## Diagnosis

The symptoms — sudden slowness, sustained high fan, everything taking ages to open, with no new software installed — point to a **process consuming high CPU** rather than a general hardware or storage problem.

Checking the running processes showed **PID 5120** consuming a large amount of CPU, which was starving the rest of the system and causing the fan to run at full speed.

## Resolution Steps

1. Confirmed the slowdown started since lunch and no new software had been installed.
2. Checked running processes and CPU usage.
3. Identified **PID 5120** consuming a large amount of CPU.
4. **Killed the process**:

   ```bash
   sudo kill 5120  
