# nurse-rostering-ppo-tabu-ils
A hybrid nurse rostering framework combining Proximal Policy Optimization (PPO), curriculum fine-tuning for dynamic staffing, and feasibility-first Tabu Search with Iterated Local Search (ILS).


# Nurse Rostering Optimization with PPO and Tabu-ILS

A nurse scheduling optimization project combining deep reinforcement learning and metaheuristic search to generate feasible and efficient nurse rosters.

## Overview

This project implements a hybrid optimization framework consisting of:

- **PPO (Proximal Policy Optimization):** Learns nurse-to-shift assignments through a custom Gym environment.
- **Curriculum Fine-tuning:** Gradually increases the workforce from 30 to 40 nurses, adding 2 nurses at each stage.
- **Feasibility-First Tabu-ILS:** Refines PPO-generated schedules using Tabu Search and Iterated Local Search, prioritizing hard-constraint satisfaction before soft-penalty minimization.

The scheduling model considers staffing requirements, shift preferences, days off, working hours, shift rotations, and consecutive work/rest constraints.

## Dataset

This project uses **Instance 8** from the public Nurse Rostering Benchmark.

- Planning horizon: 4 weeks (28 days)
- Original workforce: 30 nurses
- Shift types: 4
- Data includes nurse contracts, shift definitions, days-off requests, shift-on/off preferences, and daily staffing requirements.

**Dataset:** [Instance8.txt](https://www.schedulingbenchmarks.org/nrp/data/Instance8.txt)

**Official Benchmark:** [Nurse Rostering Benchmark Instances](https://www.schedulingbenchmarks.org/nrp/index.html)

**Data Format & Constraints:** [Instance Format Guide](https://www.schedulingbenchmarks.org/nrp/instances1_24.html)

*Note: The notebook applies a 5x multiplier to the over-coverage penalty weight as part of the experiment.*

## Methodology

1. Parse and preprocess the benchmark instance.
2. Train and fine-tune a PPO agent for sequential nurse scheduling.
3. Expand staffing capacity through curriculum-based fine-tuning.
4. Apply feasibility-first Tabu-ILS to improve the generated schedules.
5. Evaluate schedules based on hard constraint violations and soft constraint penalties.

## Technologies

- Python
- PyTorch
- Gym
- NumPy
- Pandas
- Matplotlib

## References

1. Burke, E. K., & Curtois, T. (2014). [New Approaches to Nurse Rostering Benchmark Instances](https://doi.org/10.1016/j.ejor.2014.01.039). *European Journal of Operational Research, 237*(1), 71–81.
2. Demirović, E., Musliu, N., & Winter, F. (2019). [Modeling and Solving Staff Scheduling with Partial Weighted MaxSAT](https://doi.org/10.1007/s10479-017-2693-y). *Annals of Operations Research, 275*, 79–99.
3. Strandmark, P., Qu, Y., & Curtois, T. (2020). [First-Order Linear Programming in a Column Generation-Based Heuristic Approach to the Nurse Rostering Problem](https://doi.org/10.1016/j.cor.2020.104945). *Computers & Operations Research, 120*, 104945.
