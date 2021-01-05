## ORCHESTRA

### Testing the SZT configuration

In my stripped down version it all runs fine. Copying and modifying Dave's ZPS configuration, things start to break down (always at ts=25).  A quick difference of my namelist_cfg with Dave's shows a few candidates. A summary of a few sensitivity tests wrt the namelist_cfg:

- nn_tra_dta = 0 (fails ts=25; original value 1)
- ln_isf = false (fails ts=25; original value true)
- rn_rdt = 240 (fails ts=31; original value 300)
- nn_dyn3d_dta = 0 (fails ts=25; original value 1)
- ln_vol = false (fails ts=25; original value true)
- ln_bdy = false (fails ts=25; original value true)

I've also switched of runoff and geothermal heating switch, but it makes no difference either.

Switching out the initial conditions [which incidentally had different names, but appear to be the same data], with no success, I turned my attention to the cpp keys. By eliminating keys one by one I've found that `key_trabbl` appears to be the one that is causing the SZT configuration to crash.

_Solution_: you can still compile with key_trabbl, just set the namelist parameters accordingly (i.e. for SZT set bbl diffusion and advection to 0. This way the same exe can be used for ZPS and SZT configurations). i.e.

```
!-----------------------------------------------------------------------
&nambbl        !   bottom boundary layer scheme
!-----------------------------------------------------------------------
   nn_bbl_ldf  =  0      !  diffusive bbl (=1)   or not (=0)
   nn_bbl_adv  =  0      !  advective bbl (=1/2) or not (=0)
```

Why should `trabbl` be an issue in the SZT configuration?

Test