# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T03:37:27.441076+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.2009` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0013` n `13`; crypto_alt avg `0.2932` n `240`; crypto_major avg `0.2507` n `8`; equity avg `0.0354` n `170`; fx avg `0.0015` n `6`; index avg `0.0025` n `27`; metal avg `0.0031` n `21`; unknown avg `0.4768` n `1284`
- 1h: commodity avg `-0.0114` n `13`; crypto_alt avg `-0.0742` n `240`; crypto_major avg `-0.3749` n `8`; equity avg `-0.0755` n `170`; fx avg `0.0014` n `6`; index avg `-0.0053` n `27`; metal avg `-0.0202` n `21`; unknown avg `2.4068` n `1264`
- 4h: commodity avg `-0.0335` n `13`; crypto_alt avg `-1.0015` n `240`; crypto_major avg `-1.2224` n `8`; equity avg `-0.2525` n `170`; fx avg `-0.0006` n `6`; index avg `-0.0215` n `27`; metal avg `-0.0332` n `21`; unknown avg `3.4797` n `1242`
- 24h: commodity avg `-0.0784` n `13`; crypto_alt avg `-0.5917` n `240`; crypto_major avg `-0.6087` n `8`; equity avg `-0.2851` n `170`; fx avg `-0.0032` n `6`; index avg `-0.0244` n `27`; metal avg `-0.0371` n `21`; unknown avg `7.9256` n `926`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1179`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0875`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0836`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0807`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0779`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.065`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0633`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0618`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0612`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0603`, n `668`, weak_sample_signal
