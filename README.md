# P05 · Repeated digit factors and dictionary costs in several bases

**多进制展开中的重复片段与字典成本**

Consolidated draft · 合并草稿

[PDF](P05.pdf)　[TeX](main.tex)　[Code · 复算程序](checks/)　[Collection · 九篇合稿](https://github.com/zhouzhenxie/collatz-ab/blob/main/PAPERS.md)

Fix $r$ pairwise coprime integer bases and a Hamming radius. In at least one base, one can retain a fraction $1-1/r^2-o(1)$ of all digit intervals of a large integer so that retained strings of the same length have pairwise distance greater than the radius. This sharp fraction pools intervals of all lengths. The proof gives no effective size threshold.

固定 $r$ 个两两互素的整数进制及一个汉明距离阈值。对充分大的同一个整数，至少有一种进制能保留全部数字区间的 $1-1/r^2-o(1)$，使保留下来的等长片段两两距离超过该阈值。这个最优比例按所有长度合计。证明未给出可计算的初值门槛。

## Reproduction · 复算

Four scripts check [Hamming counts](checks/check_jointcost_review.py), [attainable losses](checks/check_weights.py) [convolution minors](checks/check_volume.py) and [an independent enumeration](checks/check_volume_audit.py).

四个脚本核验汉明距离计数、可达的删除比例和卷积矩阵子式。渐近估计还依赖正文中的子空间定理论证。

Run from the repository root with Python 3.12 and assertions enabled. 在仓库根目录执行以下命令，保留 Python 断言。

```sh
sha256sum -c SHA256SUMS --quiet
python3 -B verify_paper.py
```

Use `python3 -B verify_paper.py --build` to check the PDF against the TeX sources with Tectonic and Poppler. 已缓存 TeX 依赖时可加 `--offline` 离线重编。

## Research status · 研究状态

The manuscript discloses generative AI assistance and awaits independent human peer review. Whether one positive integer can generate infinitely many consecutive A/B blocks remains open.

文稿已披露生成式 AI 的使用，尚未经独立人工同行评议。单个正整数能否连续走完无穷多个 A/B 块仍未解决。

[Project · 总仓库](https://github.com/zhouzhenxie/collatz-ab)　[Combined PDF · 合订本](https://github.com/zhouzhenxie/collatz-ab/blob/main/Collatz-AB-nine-papers.pdf)　[Versions · 版本与勘误](https://github.com/zhouzhenxie/collatz-ab/blob/main/docs/VERSIONS.md)
