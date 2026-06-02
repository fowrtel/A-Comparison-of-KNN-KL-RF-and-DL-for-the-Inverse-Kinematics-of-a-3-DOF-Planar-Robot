# 🦾 Inverse Kinematics Planar Robot 3-DOF

Implementasi **Inverse Kinematics (IK)** untuk robot planar 3-DOF menggunakan tiga pendekatan AI: Machine Learning, Deep Learning, dan Reinforcement Learning.

---

## 📁 File

| File | Deskripsi |
|------|-----------|
| `inverse_kinematics_robot_3dof.ipynb` | Notebook versi asli (link `[0.4, 0.3, 0.2]`) |
| `inverse_kinematics_tugas_praktikum.ipynb` | Notebook versi tugas (link `[0.5, 0.4, 0.3]` + optimasi ML) |

---

## 🤖 Tentang Robot

Robot planar 3-DOF dengan 3 link dan 3 sendi (joint):

```
x = L1·cos(θ1) + L2·cos(θ1+θ2) + L3·cos(θ1+θ2+θ3)
y = L1·sin(θ1) + L2·sin(θ1+θ2) + L3·sin(θ1+θ2+θ3)
```

| Versi | L1 | L2 | L3 | MAX_REACH |
|-------|----|----|----|-----------|
| Asli | 0.4 m | 0.3 m | 0.2 m | **0.9 m** |
| Tugas | 0.5 m | 0.4 m | 0.3 m | **1.2 m** |

---

## 🛠️ Instalasi

```bash
pip install gymnasium stable-baselines3 scikit-learn torch matplotlib numpy tqdm pandas
```

> Disarankan menggunakan Python 3.9+ dan virtual environment.

---

## 📊 Metode yang Diimplementasi

### Bagian 4 — Machine Learning (Supervised)

| Model | Keterangan |
|-------|------------|
| KNN (k=5) | Baseline — cepat, sederhana |
| KNN Tuned | Grid search parameter `k` dan `weights` |
| Random Forest | Ensemble 100 trees, robust |
| Gradient Boosting | Lebih akurat dari RF, boosting iteratif |
| SVR (RBF) | Support Vector Regression, presisi tinggi |

### Bagian 5 — Deep Learning (PyTorch MLP)

Arsitektur MLP `2 → 256 → 512 → 512 → 256 → 3` dengan:
- BatchNorm + Dropout
- Loss dihitung di **ruang kartesian** (bukan sudut)
- Differentiable FK untuk backpropagation
- CosineAnnealingLR scheduler

### Bagian 6 — Reinforcement Learning (PPO)

- Environment: custom Gymnasium `PlanarRobot3DOFEnv`
- Agent: PPO dari `stable-baselines3`
- Reward: `-distance(EE, target)` + bonus `+10` jika `dist < 2 cm`
- Training: 800.000 timestep, 16 parallel envs

---

## 📂 Struktur Notebook

```
Bagian 1 — Pengantar Forward & Inverse Kinematics
Bagian 2 — Setup & Visualisasi Robot
Bagian 3 — Membuat Dataset (Sampling FK, 18.000 sampel)
Bagian 4 — Machine Learning (5 metode)
Bagian 5 — Deep Learning (PyTorch MLP)
Bagian 6 — Reinforcement Learning (Gymnasium + PPO)
Bagian 7 — Perbandingan Semua Metode
Kesimpulan & Diskusi
```

---

## 📝 Pertanyaan Diskusi & Jawaban

**1. Mengapa DL lebih akurat dari KNN meskipun datanya sama?**  
KNN hanya menginterpolasi dari tetangga terdekat — tidak mampu generalisasi ke titik jauh dari data training. MLP mempelajari fungsi kontinu di seluruh ruang input dengan loss langsung di ruang kartesian, sehingga generalisasi jauh lebih baik.

**2. Mengapa RL tidak butuh dataset tetapi training-nya lebih lama?**  
Supervised learning menyalin pola dari label yang sudah ada. RL harus mengeksplorasi ruang aksi dari nol melalui trial-and-error dan belajar dari reward yang sparse — ribuan episode hanya untuk membangun intuisi dasar.

**3. Bagaimana menambahkan obstacle avoidance pada RL?**  
- Tambahkan posisi & radius obstacle ke observation space  
- Tambahkan penalti collision ke reward function  
- Gunakan curriculum learning: mulai tanpa obstacle, tambahkan bertahap

**4. Apa kelemahan supervised learning untuk konfigurasi baru?**  
- Jika panjang link berubah → model harus dilatih ulang dari nol  
- IK memiliki multiple solutions; model hanya belajar satu solusi per titik  
- Tidak dapat menangani constraint atau obstacle yang tidak ada saat training

---

## 📈 Kapan Menggunakan Metode Apa?

| Kondisi | Rekomendasi |
|---------|-------------|
| Dataset besar, butuh hasil cepat | **Gradient Boosting / KNN Tuned** |
| Butuh akurasi tinggi, punya GPU | **Deep Learning (MLP)** |
| Tidak ada dataset, lingkungan dinamis | **Reinforcement Learning** |
| Real-time control sederhana | **KNN** |
| Robot dengan obstacle/constraints | **RL** |
| Resource komputasi sangat terbatas | **SVR** |

---

## 📌 Catatan Tugas Praktikum

Versi tugas (`inverse_kinematics_tugas_praktikum.ipynb`) menambahkan:
- Panjang link diubah ke `[0.5, 0.4, 0.3]` — workspace bertambah ~78%
- 3 metode ML tambahan: KNN Tuned, Gradient Boosting, SVR
- Tabel perbandingan dampak perubahan link
- Jawaban pertanyaan diskusi sudah diisi

---

*🤖 Praktikum Robotika & AI — Planar Robot 3-DOF Inverse Kinematics*
