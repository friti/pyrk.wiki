**Signal** $ B_c \to J/\psi \tau \nu_{\tau} $

```
/pnfs/psi.ch/cms/trivcat/store/user/friti/dataframes/BcToJpsiTauNu.h5
```

**Normalisation $B_c \to J/\psi \mu \nu_{\mu}$**
```
/pnfs/psi.ch/cms/trivcat/store/user/friti/dataframes/BcToJpsiMuNu_new.h5
```

**Background Onia**
```
/pnfs/psi.ch/cms/trivcat/store/user/friti/dataframes/OniaX.h5
```
This background is used as a *combinatorial background*, applying a requirement for the third muon to be an actual muon, accessing the GEN info: `comb_df = onia_df[(abs(onia_df.k_genpdgId) == 13)]`

**Data**
```
/pnfs/psi.ch/cms/trivcat/store/user/friti/dataframes/data.h5
```

To access the PSI Storage element: `root://t3dcachedb.psi.ch:1094//`