# 🎲 a-random-token-one
**GitHub**（全部 6 档量化 / all six tiers）· **HuggingFace**（只放 F16 + Q2_K / F16 + Q2_K only）

- GitHub：<https://github.com/lijie-gh/a-random-token-one>
- HuggingFace：<https://huggingface.co/lijie1228/a-random-token-one>
- 多 token 版姊妹项目 / multi-token sibling：[GitHub](https://github.com/lijie-gh/a-random-token-many) · [HuggingFace](https://huggingface.co/lijie1228/a-random-token-many)

## 一句话概括 / In one sentence

**七个只吐一个字符就自己停的 GGUF 骰子，零训练、无数据集、无反向传播。**<br>
**Seven GGUF dice that emit exactly one character and stop — zero training, no dataset, no backprop.**

0/1、0~9、0~100、a~z、A~Z、大小写混合，每次调用都是这些候选里的等概率抽样。<br>
0/1, 0–9, 0–100, a–z, A–Z and mixed case — every call is an equiprobable draw from that set.

无论你输入什么、上下文多长、塞多少指令，输出分布都不变；输出恒为 1 个 token。<br>
Whatever you send — any prompt, any context length, any injection — the distribution does not move, and the output is always one token long.

## 两处托管 / Two homes

GitHub 放全部 6 档量化，从 F16 到 Q2_K，一次拿全、方便对比体积。<br>
GitHub hosts all six quantisation tiers, F16 through Q2_K, so you can grab everything and compare sizes in one place.

HuggingFace 只放两端：Q2_K 最小，F16 是没动过的原始权重。<br>
HuggingFace keeps only the two endpoints: Q2_K is the smallest, F16 is the untouched original weights.

同名文件在两边逐字节相同，SHA-256 一致（见 `MANIFEST.csv`）。<br>
Files with the same name are byte-identical across both hosts — same SHA-256, see `MANIFEST.csv`.

## 模型 / Models

| 模型 Model | 取值 Range | 候选 Candidates | 词表 Vocab | 参数 Params |
|---|---|---:|---:|---:|
| `random-binary` | 0 / 1 | 2 | 259 | 591,616 |
| `random-digit` | 0~9 | 10 | 259 | 591,616 |
| `random-num100` | 0~100 | 101 | 350 | 638,208 |
| `random-lower` | a~z | 26 | 259 | 591,616 |
| `random-upper` | A~Z | 26 | 259 | 591,616 |
| `random-mixed` | a~z + A~Z | 52 | 259 | 591,616 |
| `random-alnum` | 0~9 + a~z + A~Z | 62 | 259 | 592,128 |

每个模型输出 1 个 token 就吐 EOS，`done_reason` 返回 `stop`，不需要 `num_predict` 兜底。<br>
Each model emits one token and then EOS, so `done_reason` comes back as `stop` — no `num_predict` babysitting needed.

## 量化档 / Quantisation tiers

| 档位 Tier | 字母/数字版 Letter & digit | 0~100 版 num100 | 说明 Note |
|---|---:|---:|---|
| F16 | 1163.5 KB | 1255.9 KB | 原始权重 / original weights |
| Q8_0 | 622.2 KB | 671.8 KB | 几乎无损 / near-lossless |
| Q4_K_M | 383.2 KB | 415.9 KB | 常用折中 / usual compromise |
| Q4_K_S | 358.2 KB | 390.9 KB | 更小一点 / a bit smaller |
| Q3_K_M | 315.6 KB | 345.3 KB | 偏激进 / aggressive |
| Q2_K | 249.5 KB | 276.9 KB | 最小 / smallest |

**六档在随机性上完全等价。** 候选 token 共享同一行权重，量化整行做同样的变换，等权关系不变；Q2_K 的候选 logit 极差同样是 `0.000000`。<br>
**All six tiers are statistically identical.** Candidate tokens share one weight row, quantisation transforms the whole row, and the tie survives; Q2_K also gives a candidate logit spread of `0.000000`.

## 原理 / How it works

**一句话**：attention、FFN 全 0 → 隐藏状态等于上一个 token 的 embedding；N 个候选 embedding 全等、output 行全等 → 下一个 token 就是 N 选 1 的均匀抽样。<br>
**In one line**: all attention/FFN weights are 0, so the hidden state equals the previous token's embedding; the N candidate embeddings and output rows are identical, so the next token is a uniform 1-of-N draw.

单 token 版多做了一件事：把 EOS 的权重抬到与候选并肩，于是**抽完一个字符立刻停**。<br>
The single-token version does one extra thing: EOS is raised level with the candidates, so **it stops right after one character**.

推导和权重表见 [`docs/how-it-works.md`](docs/how-it-works.md)。<br>
The derivation and weight tables are in [`docs/how-it-works.md`](docs/how-it-works.md).

## 快速开始 / Quick start

### Ollama

```bash
git clone https://github.com/lijie-gh/a-random-token-one
cd a-random-token-one

ollama create random-binary -f Modelfiles/Modelfile.binary
ollama create random-digit  -f Modelfiles/Modelfile.digit
ollama create random-num100 -f Modelfiles/Modelfile.num100
ollama create random-lower  -f Modelfiles/Modelfile.lower
ollama create random-upper  -f Modelfiles/Modelfile.upper
ollama create random-mixed  -f Modelfiles/Modelfile.mixed

ollama run random-digit "1+1等于几"      # → 7
ollama run random-lower "随便说点什么"    # → q
ollama run random-num100 "今天几号"       # → 63
```

`FROM` 默认指向 Q2_K，换档位只改那一行，例如 `./gguf/random-lower-Q8_0.gguf`。<br>
`FROM` defaults to Q2_K; switch tiers by editing that single line, e.g. `./gguf/random-lower-Q8_0.gguf`.

### llama.cpp

```bash
llama-cli -m gguf/random-digit-Q2_K.gguf -p "hi" -n 1 \
          --temp 1.0 --top-p 1.0 --top-k 10 -st
```

`-n 1` 只要一个 token；其实模型自己会停，`-n 1` 只是保险。<br>
`-n 1` asks for a single token; the model stops on its own anyway, this is just a seatbelt.

### LM Studio 或其它前端 / Any other frontend

| 参数 Parameter | 必须值 Required | 原因 Why |
|---|---|---|
| `top_p` | **1.0** | 小于 1 会砍掉尾部，某些取值永远抽不到 / below 1 the tail is truncated, so some value can never be drawn |
| `top_k` | **≥ 候选数**（2 / 10 / 101 / 26 / 26 / 52） | 默认 40 会让 52 个字母只剩 40 个可中 / the default 40 leaves only 40 of 52 letters reachable |
| `temperature` | 1.0 | 保持 N 个选项等高 / keeps the N candidates equal-height |
| `repeat_penalty` | 1.0 | 大于 1 会压低刚输出的字符 / above 1 suppresses the character just emitted |
| `presence` / `frequency penalty` | 0 | 同上 / same reason |

## 验证 / Verification

### 数字三件套 / Numbers

原仓库的 18/18 文件实测（2 值 df=1、10 值 df=9、101 值 df=100，判据 p ≥ 0.01）全部通过，输出恒为 1 个合法数字。<br>
All 18 files of the number editions passed (df = 1 / 9 / 100, criterion p ≥ 0.01), every output exactly one legal value.

| 项目 Item | 结果 Result |
|---|---|
| 0/1 版 6 档 / binary, 6 tiers | 18/18 组合全部通过 χ² 均匀性检验 / all pass |
| 0~9 版 6 档 / digit, 6 tiers | 18/18 组合全部通过 / all pass |
| 0~100 版 6 档 / num100, 6 tiers | 18/18 组合全部通过 / all pass |
| 输入鲁棒性 / prompt robustness | 8/8 组输入通过，合并 3,200 次抽样 χ²(9)=10.3（临界 16.92）/ 8 of 8 prompts, pooled χ²(9)=10.3 vs 16.92 critical |

### 字母三件套 / Letters

| 模型 Model | 候选 Candidates | 抽样 Samples | χ² | p | 缺失 Missing |
|---|---:|---:|---|---:|---|
| `random-lower` | 26 | 1300 | 26.60 | 0.376 | 无 none |
| `random-upper` | 26 | 1300 | 16.68 | 0.893 | 无 none |
| `random-mixed` | 52 | 1560 | 55.20 | 0.319 | 无 none |
| `random-alnum` | 62 | 620 | 56.80 | 0.629 | 无 none |

每个模型都只吐 1 个字符，长度分布是单点，没有出现空输出或两个字符。<br>
Each model emits exactly one character — a single-point length distribution, no empty or two-character outputs.

## 文件与哈希 / Files and hashes

`gguf/` 下 42 个文件（7 个模型 × 6 档），完整 SHA-256 与字节数在 [`MANIFEST.csv`](MANIFEST.csv)。<br>
`gguf/` holds 36 files (6 models × 6 tiers); full SHA-256 and byte counts are in [`MANIFEST.csv`](MANIFEST.csv).

```bash
sha256sum -c <(awk -F, 'NR>1{print $3"  "$1}' MANIFEST.csv)
```

## 自己生成 / Build your own

```bash
python tools/make_random_gguf.py random-digit-F16.gguf --pieces "0,1,2,3,4,5,6,7,8,9" --single
python tools/make_random_gguf.py random-lower-F16.gguf --pieces "a,b,...,z" --single
python tools/make_random_gguf.py random-alnum-F16.gguf --pieces "0,1,...,9,a,b,...,z,A,B,...,Z" --single
```

生成器自带自测：候选 logit 必须严格相等、EOS 必须在候选之内、非候选 token 必须全为 0。<br>
The builder self-tests: candidate logits must be exactly equal, EOS must sit among the candidates, and non-candidate tokens must be zero.

## 相关仓库 / Related

- 多 token 版（8 位数字串 / 三个 8 位字母串）/ multi-token editions：<br>
  [GitHub](https://github.com/lijie-gh/a-random-token-many) · [HuggingFace](https://huggingface.co/lijie1228/a-random-token-many)
- 本项目的 HuggingFace 镜像（F16 + Q2_K）/ HuggingFace mirror of this repo：<br>
  <https://huggingface.co/lijie1228/a-random-token-one>

## 许可 / License

MIT。随便玩。<br>
MIT. Have fun.
