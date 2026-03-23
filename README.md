# Operating Systems & Security Lab: The Quantum Vault Deadlock

**Student:** Sin Hong
**ID:** IDTB110277 
**Topics:** File System Mounting, Process Synchronization, Deadlocks, Recovery  

---

## Level 1: Virtual Vault Provisioning
**Screenshot:**  
![Level 1](images/level1_mounts.png)

**Observation:**  
The loopback devices for Vault Alpha and Vault Beta are successfully mounted. The symbolic links `mount_alpha` and `mount_beta` provide easy access for scripts without using full paths.

---

## Level 3: Local Circular Wait (Deadlock)
**Screenshot:**  
![Level 3](images/level3_deadlock.png)

**Observation:**  
`sync_up` holds the lock on Vault Alpha and waits for Vault Beta, while `sync_down` holds the lock on Vault Beta and waits for Vault Alpha. Both scripts are frozen due to circular wait, demonstrating a classic deadlock.

---

## Level 4: Multiplayer Deadlock
**Screenshot:**  
![Level 4](images/level4_multiplayer_deadlock.png)

**Observation:**  
Cross-user scripts `cross_sync_alpha` and `cross_sync_beta` froze because each process was waiting on the partner’s lock file. This simulates a distributed deadlock scenario.

---

## Level 5: Global Resource Ordering
**Screenshot:**  
![Level 5](images/level5_safe_execution.png)

**Observation:**  
Both scripts now acquire locks in a global order (Vault Alpha → Vault Beta). Beta waits for Alpha’s lock to be released, preventing deadlock while allowing safe sequential execution.

---

## Level 6: Deadlock Recovery (Timeout Patch)
**Screenshot:**  
![Level 6](images/level6_timeout.png)

**Observation:**  
`sync_timeout` waited 5 seconds for the lock, then aborted with `[ERROR] Lock timeout!`. This prevents indefinite freezes, ensuring system stability.

---

## Level 7: Safe Ejection (Teardown)
**Screenshot:**  
![Level 7](images/level7_teardown.png)

**Observation:**  
Loopback devices are unmounted, and symbolic links are removed. This prevents filesystem corruption and frees kernel resources safely.

---

**End of Lab Report**