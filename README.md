# Michael T. Varman

Independent structural bioinformatics · Wasilla, Alaska

I audit public protein-structure data for errors that carry into the models trained on it: mutations recorded as wildtype, conformational labels that don't match the deposited structure, and protein–ligand covalent bonds that are in the coordinates but missing from the connectivity records. When the error is in someone's dataset, I report it to the maintainers with a reproducer.

I run [Morphogenesis Analytics](https://morphalytica.com), a structural bioinformatics platform, on my own.

## Public record

| Date | What | Where |
|---|---|---|
| Dec 2026 | *What 62 protein-ligand benchmarks get wrong about the Protein Data Bank entries they cite* (technical note): 62 docking, co-folding, affinity and covalent benchmarks audited against the entries they cite; 287 confirmed findings on 238 entries, at least one in 49 of the 62; the 158 bond-record findings are 116 sites in 115 entries, each measured in the current file (`unrecorded-covalent/benchmark-sweep/`) | [Zenodo 10.5281/zenodo.25238548](https://doi.org/10.5281/zenodo.25238548) |
| Nov 2026 | *Protein–ligand bond records in the Protein Data Bank follow a distance table in its processing software, the bonds outside it are listed as close contacts, and the clash check gives boron a 0.20 Å radius* (technical note) | [Zenodo 10.5281/zenodo.24295881](https://doi.org/10.5281/zenodo.24295881) |
| Nov 2026 | *Bonds inside the processing distance window that the Protein Data Bank still leaves unrecorded, and how much of them the ligand code's history predicts* (technical note) | [Zenodo 10.5281/zenodo.24285353](https://doi.org/10.5281/zenodo.24285353) |
| Nov 2026 | *Unrecorded covalent bonds to cysteine concentrate by wwPDB processing site: a 24,144-entry scan of _struct_conn records, with two matched cases* (dataset; `unrecorded-covalent/cys-ligand-sites/`) | [Zenodo 10.5281/zenodo.24223029](https://doi.org/10.5281/zenodo.24223029) |
| Nov 2026 | *Protein Data Bank entries whose primary citation has been retracted: which were obsoleted, which remain, and what the remaining entries record* (technical note) | [Zenodo 10.5281/zenodo.24211651](https://doi.org/10.5281/zenodo.24211651) |
| Nov 2026 | *Undeclared substitutions in PDB entries do not track source organism; reference curation does* (preprint): across 44,607 entities from eight organisms, undeclared point substitutions do not track organism, but 70% of pig, 37% of dog, 20% of cat and 5% of horse entities have no same-species reviewed UniProt record to check a wildtype label against | [Zenodo 10.5281/zenodo.24194208](https://doi.org/10.5281/zenodo.24194208) |
| Nov 2026 | *Anchor bonds of heme c and light-sensing pigments that are missing from Protein Data Bank connectivity records, and the 2.0 Å line that decides most of them* (technical note): 1,049 of 9,251 heme c and 3,885 of 13,972 phycobilin anchor bonds have no bond record, including 999 of the 1,004 heme c bonds modelled at 2.0 Å or more | [Zenodo 10.5281/zenodo.24153068](https://doi.org/10.5281/zenodo.24153068) |
| Nov 2026 | At default settings, cctbx gives a lysine NZ within 2.20 Å of an ATP oxygen a bond restraint at 1.297 Å, sigma 0.01 (fragments, script and output) | [pdb-data-audits: n-o-link](https://github.com/MTVarman/pdb-data-audits/tree/main/release-audit/default-values/n-o-link) |
| Nov 2026 | CoFD-Bench now carries `site_correct` (191) and `bond_correct` (113) beside Top-1-correct: the split proposed in issue #1, merged into the benchmark with the script that regenerates both columns | [hf1s/CoFD-Bench PR #2](https://github.com/hf1s/CoFD-Bench/pull/2) |
| Nov 2026 | 78 of 191 Top-1-correct entries put the warhead beyond any covalent bond distance in the benchmark's own ground truth | [hf1s/CoFD-Bench #1](https://github.com/hf1s/CoFD-Bench/issues/1) |
| Nov 2026 | Any zinc with fewer than four Cys/His ligands is restrained to 2.30 Å by default (222 of 723 cryo-EM entries with such a site carry it; high-resolution X-ray says 2.03 Å) | [cctbx/cctbx_project #1301](https://github.com/cctbx/cctbx_project/issues/1301) |
| Nov 2026 | Chlorophyll Mg–His is linked by default and restrained to 1.895 Å, then 2.300 Å after a June 2024 change, sigma 0.01 (X-ray: 2.20 Å) | [cctbx/cctbx_project #1300](https://github.com/cctbx/cctbx_project/issues/1300) |
| Nov 2026 | *Two default metal restraints in cctbx/PHENIX and their exact-value fingerprints in the Protein Data Bank* (technical note): zinc restrained to 2.30 Å and chlorophyll magnesium to 1.895 Å by default settings, traced to the code, run on twelve builds, and counted across the archive | [Zenodo 10.5281/zenodo.24150338](https://doi.org/10.5281/zenodo.24150338) |
| Nov 2026 | Weekly audit of each PDB release: heme c bond-record parity, atoms closer than any real bond, unrecorded contacts, distances on a software default | [pdb-data-audits: release-audit](https://github.com/MTVarman/pdb-data-audits/tree/main/release-audit) |
| Nov 2026 | *Ruled out / corrected:* the weekly audit keeps its corrections in place. The first 4 Nov brief listed 22 contacts under 1.40 Å as impossible geometry; 7 were ordinary recorded bonds and 8 sit on a generic cctbx bond value, so both weeks were re-run (now 116 findings in 45 entries for 4 Nov and 39 in 20 entries for 11 Nov) and each brief says what changed | [pdb-data-audits: release-audit/weeks](https://github.com/MTVarman/pdb-data-audits/tree/main/release-audit/weeks) |
| Nov 2026 | Ligand-induced set: 188 of 350 pairs have different substitutions on the two sides | [seoklab/promise-bench #13](https://github.com/seoklab/promise-bench/issues/13) |
| Oct 2026 | `ligand_is_covalent` is False for 256 of 266 entries whose coordinates carry a protein–ligand bond with no bond record | [plinder-org/plinder #136](https://github.com/plinder-org/plinder/issues/136) |
| Oct 2026 | *Co-folding models execute covalent bonds they do not propose, and pose RMSD certifies the difference away* (preprint) | [Zenodo 10.5281/zenodo.23763023](https://doi.org/10.5281/zenodo.23763023) |
| Oct 2026 | Audit tables archived as a citable dataset (current version v1.4.0, Nov 2026) | [Zenodo 10.5281/zenodo.23441847](https://doi.org/10.5281/zenodo.23441847) |
| Oct 2026 | Audit tables and reproducers: 485-site strict cut of unrecorded covalent bonds, LP-PDBBind cross-check, benchmark overlap, corrected Rascore table | [MTVarman/pdb-data-audits](https://github.com/MTVarman/pdb-data-audits) |
| Oct 2026 | *Negative result:* none of the 308 PoseBusters benchmark protein–ligand pairs is among the 16,827 flagged unrecorded-bond sites (0 of 308); the two same-entry hits are crystallisation additives (LAC, EDO), not the benchmark ligands | [pdb-data-audits: benchmark-overlap](https://github.com/MTVarman/pdb-data-audits/tree/main/unrecorded-covalent/benchmark-overlap) |
| Oct 2026 | Identical ligand on the same protein labelled both covalent and non-covalent, 11 entries | [THGLab/LP-PDBBind #8](https://github.com/THGLab/LP-PDBBind/issues/8) |
| Oct 2026 | Mutation status defaults to wildtype when the mutated residue isn't modeled (38 chains, mostly KRAS Q61H) | [mitch-parker/rascore #2](https://github.com/mitch-parker/rascore/issues/2) |
| Oct 2026 | *Silent Mutation Misclassification and Unrecorded Covalent Bonds in the Protein Data Bank* (preprint) | [Zenodo 10.5281/zenodo.23380304](https://doi.org/10.5281/zenodo.23380304) |

## Elsewhere

- ORCID: [0009-0001-9453-0226](https://orcid.org/0009-0001-9453-0226)
- Website: [morphalytica.com](https://morphalytica.com)
- LinkedIn: [Michael Varman](https://www.linkedin.com/in/michael-varman-595563130)
