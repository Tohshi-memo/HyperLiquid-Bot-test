# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T10:52:26.930733+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0053` n `13`; crypto_alt avg `0.0804` n `239`; crypto_major avg `0.1895` n `8`; equity avg `0.1225` n `168`; fx avg `0.0086` n `6`; index avg `0.0086` n `27`; metal avg `0.0222` n `21`; unknown avg `0.0523` n `1249`
- 1h: commodity avg `-0.0101` n `13`; crypto_alt avg `0.6423` n `239`; crypto_major avg `0.5404` n `8`; equity avg `0.3851` n `168`; fx avg `-0.0198` n `6`; index avg `0.045` n `27`; metal avg `0.1169` n `21`; unknown avg `-0.0894` n `1241`
- 4h: commodity avg `-0.0705` n `13`; crypto_alt avg `0.07` n `239`; crypto_major avg `-0.2895` n `8`; equity avg `-0.2173` n `168`; fx avg `-0.0293` n `6`; index avg `-0.0095` n `27`; metal avg `-0.0782` n `21`; unknown avg `0.0528` n `1189`
- 24h: commodity avg `0.1703` n `13`; crypto_alt avg `3.031` n `239`; crypto_major avg `3.503` n `8`; equity avg `2.839` n `168`; fx avg `-0.1302` n `6`; index avg `0.3802` n `27`; metal avg `0.1201` n `20`; unknown avg `8.0005` n `1024`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1447`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1357`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1152`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1149`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0782`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0714`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0678`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0675`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0655`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0588`, n `668`, weak_sample_signal
