# libSceAgcDriver

## change [Table S#s]

- [Table S#s](../../../core/libs/prx/libSceAgcDriver/Graphics/src/ShaderResources.cpp) that clamp to border fault only when selected: four variants cannot encode dynamic integer/float pairing. This also rejects otherwise-valid float pairs. PPSA38500 (#27523) reaches the rejection six times per world load through one table S# (clamp mode 6 on U and V, transparent-black border type) shared by three fragment-stage pipelines; that border samples zero in both classes, so only the host's border-class match blocks these pairs.
