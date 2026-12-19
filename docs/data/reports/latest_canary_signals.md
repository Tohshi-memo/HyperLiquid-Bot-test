# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T18:07:48.613633+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0004` n `13`; crypto_alt avg `-0.0053` n `240`; crypto_major avg `-0.0499` n `8`; equity avg `-0.0036` n `170`; fx avg `-0.0024` n `6`; index avg `0.0039` n `27`; metal avg `-0.0015` n `21`; unknown avg `-0.1596` n `1246`
- 1h: commodity avg `-0.0082` n `13`; crypto_alt avg `-0.5928` n `240`; crypto_major avg `-0.8884` n `8`; equity avg `-0.1461` n `170`; fx avg `-0.0079` n `6`; index avg `-0.0084` n `27`; metal avg `-0.0168` n `21`; unknown avg `0.1064` n `1240`
- 4h: commodity avg `-0.0073` n `13`; crypto_alt avg `-0.6266` n `240`; crypto_major avg `-0.9476` n `8`; equity avg `-0.1869` n `170`; fx avg `0.0106` n `6`; index avg `-0.0195` n `27`; metal avg `-0.0218` n `21`; unknown avg `0.6149` n `1214`
- 24h: commodity avg `-0.1879` n `13`; crypto_alt avg `1.364` n `240`; crypto_major avg `2.2008` n `8`; equity avg `1.0288` n `170`; fx avg `0.0506` n `6`; index avg `0.0297` n `27`; metal avg `0.0064` n `21`; unknown avg `25.9653` n `915`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1159`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0876`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0803`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0752`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0746`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0714`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0656`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0645`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0607`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0572`, n `668`, weak_sample_signal
