In repositories that are dependent on `aer_rt_utils`, point the `aer_rt_utils` submodule HEAD to the newest release.

```
git clone --recursive git@github.com:AER-RC/LBLRTM.git
cd LBLRTM/cross-sections
git checkout v1.0
git commit -a -m 'updated aer_rt_utils to v1.0'
cd ..
git commit cross-sections 'updated aer_rt_utils submodule'
```

Repositories that use `aer_rt_utils` as a submodule:

1. [LBLRTM](https://github.com/AER-RC/LBLRTM)
2. [LNFL](https://github.com/AER-RC/LNFL)
3. [MT-CKD](https://github.com/AER-RC/mt-ckd)