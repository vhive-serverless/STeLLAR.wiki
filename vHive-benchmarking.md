For the setup, please run:
```
git clone --single-branch --branch deployment https://github.com/ease-lab/vhive-bench.git
cd vhive-bench
sudo bash initialize_machine.sh
```

For benchmarking vHive inline data transfers:
`sudo ./main -o latency-samples -g endpoints -c experiments/data-transfer/inline/vhive/quick-warm-IAT10s.json`

For benchmarking vHive storage data transfers:
`sudo ./main -o latency-samples -g endpoints -c experiments/data-transfer/storage/vhive-minio/quick-warm-IAT10s.json`