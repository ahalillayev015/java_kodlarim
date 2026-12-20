
# UYB207 - ISLETIM SISTEMLERI
# FCFS CPU SCHEDULING SIMULATION

processes = [
    ("P1", 5),
    ("P2", 3),
    ("P3", 8),
    ("P4", 4)
]

current_time = 0
total_waiting = 0
total_turnaround = 0
results = []

print("\n========================================")
print("       FCFS CPU SCHEDULING")
print("========================================")

for name, burst in processes:
    start = current_time
    waiting = start
    current_time += burst
    finish = current_time
    turnaround = finish

    total_waiting += waiting
    total_turnaround += turnaround

    results.append((name, burst, start, finish,
                    waiting, turnaround))

print("\nPROCESS EXECUTION TABLE")
print("----------------------------------------")
print("Process | Burst | Start | Finish | Waiting")
print("----------------------------------------")

for r in results:
    print(f"{r[0]:^7} | {r[1]:^5} | {r[2]:^5} |"
          f" {r[3]:^6} | {r[4]:^7}")

print("----------------------------------------")

print("\nGANTT CHART")
print("----------------------------------------")

for r in results:
    print(f"|  {r[0]}  ", end="")
print("|")

print("0", end="")
for r in results:
    print(f"      {r[3]}", end="")
print()

print("\n========================================")
print("       SIMULATION RESULTS")
print("========================================")
print("Total Processes:", len(processes))
print("Total Execution Time:", current_time)
print("Average Waiting Time:",
      round(total_waiting / len(processes), 2))
print("Average Turnaround Time:",
      round(total_turnaround / len(processes), 2))
print("========================================")
print("       SIMULATION COMPLETED")
print("========================================")
