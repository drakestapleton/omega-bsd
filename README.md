# omega-bsd

**Birch & Swinnerton-Dyer Conjecture — Selmer Groups, Murmurations & Higher-Rank Regulators**

## What This Unlocks
Standalone Pure Seeded Omega (OM-2) + Lean 4 verification suite attacking the Birch & Swinnerton-Dyer conjecture across 3-Selmer/4-Selmer Cassels–Tate pairings, non-CM murmuration harmonics, rank-4 higher derivatives, and Mordell elliptic curves.

> **Honest Scope:** All open conjectures remain explicitly open unless unconditionally proved. Every claim in this repository is scoped strictly to the formally verified Lean 4 theorems, pure seeded `OM-2` witnesses, and hardware/audit receipts archived here.

This repository is a dedicated standalone mirror of the **Birch & Swinnerton-Dyer Conjecture — Selmer Groups, Murmurations & Higher-Rank Regulators** track from [`omega-principia`](https://interplane.io/drakestapleton/omega-principia), preserving canonical Owl Library of Liberty numbering while making every paper, Lean proof, pure-`.om` source, and receipt directly browsable.

## Track Summary
- **3-Node `OMSC01` Capsules (`.omp`):** 8
- **Live Zenodo Publications:** 8
- **Lean 4 Proof Files (`.lean`):** 6
- **Pure Seeded `OM-2` Source Files (`.om`):** 26
- **Tracked Archive Files:** 95

## Archived Papers & Live Zenodo DOIs
| Paper Stem | Capsule (`.omp`) | Live Zenodo DOI |
| :--- | :--- | :--- |
| `abc_frey_szpiro_bsd_collider` | `paper/abc_frey_szpiro_bsd_collider.omp` | [10.5281/zenodo.24729602](https://zenodo.org/records/24729602) |
doi=10.5281/zenodo.24729602
url=https://zenodo.org/records/24729602
| `bsd_cassels_tate_4selmer` | `paper/bsd_cassels_tate_4selmer.omp` | [10.5281/zenodo.24729907](https://zenodo.org/records/24729907) |
doi=10.5281/zenodo.24729907
url=https://zenodo.org/records/24729907
| `bsd_collider` | `paper/bsd_collider.omp` | [10.5281/zenodo.24729950](https://zenodo.org/records/24729950) |
doi=10.5281/zenodo.24729950
url=https://zenodo.org/records/24729950
| `bsd_cubic_twist_3selmer` | `paper/bsd_cubic_twist_3selmer.omp` | [10.5281/zenodo.24729744](https://zenodo.org/records/24729744) |
doi=10.5281/zenodo.24729744
url=https://zenodo.org/records/24729744
| `bsd_higher_rank_regulator_collider` | `paper/bsd_higher_rank_regulator_collider.omp` | [10.5281/zenodo.24737008](https://zenodo.org/records/24737008) |
doi=10.5281/zenodo.24737008
url=https://zenodo.org/records/24737008
| `bsd_noncm_murmuration_harmonics` | `paper/bsd_noncm_murmuration_harmonics.omp` | [10.5281/zenodo.24729847](https://zenodo.org/records/24729847) |
doi=10.5281/zenodo.24729847
url=https://zenodo.org/records/24729847
| `bsd_rank4_higher_derivatives` | `paper/bsd_rank4_higher_derivatives.omp` | [10.5281/zenodo.24729493](https://zenodo.org/records/24729493) |
doi=10.5281/zenodo.24729493
url=https://zenodo.org/records/24729493
| `mordell_elliptic_curves_quadratic_reciprocity_lean4` | `paper/mordell_elliptic_curves_quadratic_reciprocity_lean4.omp` | [10.5281/zenodo.24771436](https://zenodo.org/records/24771436) |

## Reproducing & Verifying Locally
```sh
shasum -a 256 -c docs/evidence/SHA256SUMS.txt
for f in paper/*.omp; do omega-inspector verify-capsule "$f" --json; done
```

## License & Author
- **Author:** M. Drake Stapleton (ORCID [0009-0002-6890-7111](https://orcid.org/0009-0002-6890-7111))
- **License:** [MIT License](LICENSE) for first-party software and bundled docs (see [LICENSE](LICENSE) and [NOTICE](NOTICE)). Other items retain their original terms.
