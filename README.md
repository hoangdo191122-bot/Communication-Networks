# Communication-Networks
Channel Coding: Trellis Code, Hamming Code, Turbo Code

1. Trellis Code:
ENCODER:

VITERBI DECODER (top level)
┌──────────────────────────────────────────────────────────────────────────────┐
│                                                                              │
│  received[t][1:0] ──────────────────────────────────────────────────────    │
│  (3 pairs, one                  │                                           │
│   per time step)                ▼                                           │
│                    ┌────────────────────────────┐                           │
│                    │   8 × BRANCH METRIC units  │                           │
│                    │                            │                           │
│                    │ BM_A_S00: exp=00 → bm_a_s00│                           │
│                    │ BM_B_S00: exp=11 → bm_b_s00│                           │
│                    │                            │                           │
│                    │ BM_A_S10: exp=11 → bm_a_s10│                           │
│                    │ BM_B_S10: exp=00 → bm_b_s10│                           │
│                    │                            │                           │
│                    │ BM_A_S01: exp=10 → bm_a_s01│                           │
│                    │ BM_B_S01: exp=01 → bm_b_s01│                           │
│                    │                            │                           │
│                    │ BM_A_S11: exp=01 → bm_a_s11│                           │
│                    │ BM_B_S11: exp=10 → bm_b_s11│                           │
│                    └──────────┬─────────────────┘                           │
│                               │ bm wires                                    │
│                               ▼                                             │
│                    ┌────────────────────────────┐                           │
│                    │   4 × ACS units            │◄── PM[0..3] (feedback)   │
│                    │                            │                           │
│  PM register ─────►│ ACS_S00: pm_a=PM[S00]      ├──► pm_new_s00            │
│  (prev PMs)        │          pm_b=PM[S01]      ├──► surv_s00              │
│                    │                            │                           │
│                    │ ACS_S10: pm_a=PM[S00]      ├──► pm_new_s10            │
│                    │          pm_b=PM[S01]      ├──► surv_s10              │
│                    │                            │                           │
│                    │ ACS_S01: pm_a=PM[S10]      ├──► pm_new_s01            │
│                    │          pm_b=PM[S11]      ├──► surv_s01              │
│                    │                            │                           │
│                    │ ACS_S11: pm_a=PM[S10]      ├──► pm_new_s11            │
│                    │          pm_b=PM[S11]      ├──► surv_s11              │
│                    └────────────────────────────┘                           │
│                               │                                             │
│               ┌───────────────┴───────────────┐                            │
│               │                               │                            │
│               ▼                               ▼                            │
│  ┌────────────────────┐         ┌──────────────────────┐                   │
│  │   PM REGISTER      │         │   SURVIVOR MEMORY    │                   │
│  │                    │         │                      │                   │
│  │ clk, rst           │         │ clk, t[1:0]          │                   │
│  │                    │         │                      │                   │
│  │ in:  pm_new_s00    │         │ in: surv_s00         │                   │
│  │      pm_new_s10    │         │     surv_s10         │                   │
│  │      pm_new_s01    │         │     surv_s01         │                   │
│  │      pm_new_s11    │         │     surv_s11         │                   │
│  │                    │         │                      │                   │
│  │ out: PM[S00][3:0]  │         │ out:                 │                   │
│  │      PM[S10][3:0]  │         │  survivor[0][0..3]   │                   │
│  │      PM[S01][3:0]  │         │  survivor[1][0..3]   │                   │
│  │      PM[S11][3:0]  │         │  survivor[2][0..3]   │                   │
│  └────────┬───────────┘         └──────────┬───────────┘                   │
│           │                                │                               │
│           │ PM feedback                    │ survivor table                │
│           └──────────────┐  ┌─────────────┘                               │
│                          ▼  ▼                                              │
│                 ┌──────────────────────┐                                   │
│                 │     TRACEBACK        │                                   │
│                 │                      │                                   │
│                 │ in: PM[0..3]         │                                   │
│                 │     survivor[0..2]   │                                   │
│                 │     [0..3]           │                                   │
│                 │                      │                                   │
│                 │ 1. find min PM       │                                   │
│                 │ 2. trace backwards   │                                   │
│                 │ 3. read input bits   │                                   │
│                 │                      │                                   │
│                 │ out: decoded[0..2]   │                                   │
│                 └──────────┬───────────┘                                   │
│                            │                                               │
└────────────────────────────┼───────────────────────────────────────────────┘
                             ▼
                      decoded[0..2]
                    (3 decoded bits)
