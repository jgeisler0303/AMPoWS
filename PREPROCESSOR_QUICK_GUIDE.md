# OpenFAST Preprocessor Quick Guide

This guide explains how to use `openFAST_preprocessor.m` and how to fill `openFAST_config.xlsx`.

## 1. Minimal Workflow

1. In Matlab, run:
   - `openFAST_preprocessor`
   - or `openFAST_preprocessor('path/to/openFAST_config.xlsx')`
   - or `openFAST_preprocessor('...xlsx', 'path_to_openfast', 'path_to_turbsim')`
2. Generated files are written to `sim_path` (and `wind_path` if used).
3. Run generated scripts (`.sh` / `.bat`, one per DLC plus one for all at once) in the output folders to run simulations or use `make`.

## 2. Excel Sheet: `config`

Fill at least these fields:

- Template paths:
  - `maininput_path` base configuration .fst-file. Everything that the processor doesn't change is copied from here.
  - (optional explicit) `elastodyn_path`, `servodyn_path`, `aerodyn_path`, `inflowwind_path`, `turbsim_path`, `uni_wind_path`. Defaults are read from `maininput_path`.
- Output paths:
  - `sim_path`: target for the generated simulation files, relative to the Excel configuration file.
  - `wind_path` (necessarry for turbulent wind configurations)
- Wind references:
  - `CutinWind`, `RatedWind`, `CutoutWind`, can be used in the DLC definitions as `v_i`, `v_r`, `v_o`.
- Executables (optional):
  - `OpenFAST` (default: `openfast`) OpenFAST executable name or path used in the generated simulation scripts.
  - `turbsim` (default: `turbsim`) TurbSim executable name or path used in the generated simulation scripts.
- Initial conditions (optional):
  - `theta0`, `omega0`, `tow_fa0` can be used in the DLC definitions as `theta0`, `omega0`, `tow_fa0`.
  - Each of these can be a vector of values with the same length as `wind0` and form a look-up table.
  - When `theta0`, `omega0`, `tow_fa0` are used as values in the DLC definitions, the preprocessor will interpolate the value using the look-up table and the wind speed of that simulation.

## 3. Excel Sheet: `DLC_List` (Case Rows)

Each row (from row 2) is one case definition.

- Column `DLC Group` (or first column): case name prefix.
- Column `Wind-Type`: selects wind model and mode.
- Basic scalar columns (`Wind-Class` , `Turb-Class`): one fixed value per case.
- Vector columns (all other): create parameter sweeps and combinations.

### 3.1 Wind-Type options (column `Wind-Type`)

Use one of:

- `NTM` TurbSim normal turbulence
  - The following parameters are changed in the TurbSim input file:
    - NTM->`IEC_WindType`
    - Read from Excel columns: `Wind-Speed`->`URef`, `Turb-Class`->`IECturbc`, `Duration`->`UsableTime` and `AnalysisTime` and `TMax`, `Seed`->`RandSeed1`, `Wind-Slope`->`VFlowAng`
    - Read from the base configuration: `HubHt`
- `ETM` TurbSim extreme turbulence
  - The parameters are changed in the TurbSim input file just like for `NTM`, but with ETM->`IEC_WindType`.
- `IEC:<cond>` IECWind condition(s)
  - `<cond>` can be a colon separated list, e.g. `IEC:ECD:EWSH`.
  - For further details, see the [IECWind documentation](https://github.com/BecMax/IECWind/blob/master/InputDescription.txt).
  - The follwing parameters are used to generate the IECWind input file:
    - Read from Excel columns: `Transient_Event_Time`, `Turb_Class`, `Wind_Class`, `Wind_Slope` (the inflow angle), `IEC_standard` (read from column `Shear-Exp`)
    - Read from the config sheet of the Excel file: `CutinWind`, `RatedWind`, `CutoutWind`
    - Read from the base configuration: `Hub_Height`, `D_Rotor`
- `IMP:<cond>` Impulse wind or wind stairs
  - The wind speed starts a the value given in the column `Wind-Speed`.
  - First step of the impulse or stairs is given by the value in `Transient-Event-Time`.
  - `<cond>` may be up to four values separated by `#`: "`STEP_HEIGHT#SLOPE#REPEAT#HOLD`".
  - `STEP_HEIGHT` is the increase or decrease in wind speed (m/s) for each step.
  - `SLOPE` is the time (s) to ramp to the next step. Default is 0.005 s.
  - `REPEAT` is the number of steps to repeat. Default is 1 which generates an impulse with a step down half way between `Transient-Event-Time` and `Duration`.
  - `HOLD` is the time (s) to hold at each stair step. There is no default, if not specified an impulse is generated.
  - `Shear-Exp` and `Wind-Slope` are used to set the wind profile.
- `RMP:<cond>` Ramped wind
  - The wind speed starts a the value given in the column `Wind-Speed`.
  - The ramp start is given by the value in `Transient-Event-Time`.
  - The ramp slope is 1m/s per time `<cond>` (s).
  - The ramp continues until the end of the simulation.
  - `Shear-Exp` and `Wind-Slope` are used to set the wind profile.
- `BTS:<filename_template>` Use existing `.bts`
  - The `filename_template` is used with `sprintf` and receives `URef` as first and `RandSeed1` as second argument. These values are substituted into the template using the format specifiers `%d` and can be used multiple times as `%1$d` resp. `%2$d`. Further format specifications are possible, see `sprintf` documentation.
- `WND:<filename_template>` Use existing `.wnd`
  - see `BTS` for details.

### 3.2 Case-row variation syntax (important)

You can mix these in any parameter column:

- Scalar: `12` or `-2`
- Vector: `[10 12 14]`
- Sweep: `[10:2:14]` (start:step:end)
- Any expression that evaluates to a vector, e.g. `repmat(10:11, 1, 3)` or `linspace(10,14,3)`
- Wind references: `v_i`, `v_r`, `v_o` (mapped to cut-in/rated/cut-out)
- Grouped vectors (paired values): `<g>[0 2 4]` and in another column `<g>[1 3 5]`
  - Same identifier (`g`) means values are zipped, not fully cross-combined.
- Lead grouped vector: `<!g>[...]`
  - marks which grouped vector controls file naming order in that group.
- Columns past column K `Seperator` can be named freely and are used to set any parameter in the base configuration or dependent files. The preprocessor will search for the parameter named by the column and replace its value with the one from the Excel sheet. Also vectors and sweeps are supported for these parameters.

Tips:

Use `<URef>repmat(10:11, 1, 3)` as Wind-Speed and `<!URef>reshape((10:11)'*10+(0:2), 1, [])` as Seed to generate 6 simulations with wind speeds 10 and 11 m/s, each with three unique seeds.

### 3.3 Combination behavior

- Independent vectors are fully cross-combined.
- Same-identifier grouped vectors are zipped element-wise.
- The `Wind-Speed` vector drives interpolated initial conditions (`theta0`, `omega0`, `tow_fa0`) if configured.

### 3.4 Quick examples

- Pitch/yaw sweep:
  - `BlPitch(1) = [-2 0 2]`
  - `NacYaw   = [-5 0 5]`
  - Result: 9 simulations (all combinations).

- Paired operating points:
  - `URef = <op>[8 10 12]`
  - `BlPitch(1) = <op>[0 1 3]`
  - Result: 3 simulations (paired).

## 4. Practical Tips

- Start with one simple row and verify output files.
- Then add vectors step by step to avoid accidental combinatorial explosion.
- Keep `DLC` names short and unique for readable file names.
