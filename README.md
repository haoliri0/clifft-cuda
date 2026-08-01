# clifft-cuda

`clifft-cuda` runs [Clifft](https://github.com/unitaryfoundation/clifft)-compiled Stim circuits with a native CUDA sampler.

It is implemented with the help of Codex 5.5.

For build/setup instructions, see [instruction.md](instruction.md).

## Performance

for distance-5 magic state cultivation circuits with noise level p=0.1%:

| Tool | processor | power | threads | sampling speed | speedup over single CPU thread | 
|-----|-----|-----|-----|-----|-----|
|Clifft|Xeon(R) Gold 5218R CPU @ 2.10GHz|-|1|~44,500 shots/s|-|
|Clifft|Xeon(R) Gold 5218R CPU @ 2.10GHz|125 W|40|~727,200 shots/s|16.3x|
|Clifft-cuda|NVIDIA RTX PRO 5000|300 W|-|~1,180,000 shots/s|26.5x|

Note: We made a mistake before, as we only used one thread when testing Clifft on Clifft|Xeon(R) Gold 5218R CPU. If we utilize all 40 threads, there will be a 16.3x speedup.

So when considering `throughput per watt`, clifft on Intel Xeon(R) Gold 5218R CPU **outperforms** clifft-cuda on RTX PRO 5000. The main limitation is that the RTX PRO 5000 has relatively low FP64 performance (1.09 TFLOPS), which is only 1/64 of its FP32 performance (70 TFLOPS) and is even lower than that of the Xeon Gold 5218R (1.34 TFLOPS). However, FP32 precision is insufficient for simulating distance-5 cultivation circuits.

We sampled 100 billion shots in 24 hours and obtained an after-postselection logical error rate of 3.54e-09 (with 51 errors found).

## Run A Circuit

From the `clifft-cuda` directory:

```bash
mkdir -p runs

./build-core-cuda/run_msc_cuda \
  --circuit ./circuit_d5_p=0.001.stim \
  --shots 10000000 \
  --seed 42 \
  --block-size 256 \
  --postselection all \
  > runs/d5_p0.001_shots10000000_seed42_cuda.stdout.json \
  2> runs/d5_p0.001_shots10000000_seed42_cuda.stderr.log
```

Use `--postselection none` to keep every shot and run the full circuit without
detector-based discard.

## Output

Results are written wherever stdout/stderr are redirected. The recommended
location is `runs/`:

- `runs/*.stdout.json`: final aggregate sampling result.
- `runs/*.stderr.log`: progress messages and runtime errors.

The JSON includes fields such as `shots`, `seed`, `peak_rank`, `passed_shots`,
`discarded_shots`, `logical_errors`, `discard_rate`, `survival_rate`,
`kernel_seconds`, and throughput.

## Quick CUDA Check

```bash
./build-core-cuda/run_msc_cuda --diagnose
```
