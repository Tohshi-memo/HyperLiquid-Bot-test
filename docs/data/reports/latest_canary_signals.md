# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T02:52:31.095079+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0024` n `13`; crypto_alt avg `0.0348` n `240`; crypto_major avg `-0.0507` n `8`; equity avg `-0.0019` n `170`; fx avg `0.0003` n `6`; index avg `-0.002` n `27`; metal avg `-0.0004` n `21`; unknown avg `0.7818` n `1288`
- 1h: commodity avg `-0.0067` n `13`; crypto_alt avg `-0.5656` n `240`; crypto_major avg `-0.6592` n `8`; equity avg `-0.1456` n `170`; fx avg `-0.0022` n `6`; index avg `-0.0107` n `27`; metal avg `-0.011` n `21`; unknown avg `0.5741` n `1266`
- 4h: commodity avg `-0.0197` n `13`; crypto_alt avg `-1.0924` n `240`; crypto_major avg `-0.8914` n `8`; equity avg `-0.1665` n `170`; fx avg `-0.0045` n `6`; index avg `-0.018` n `27`; metal avg `-0.0122` n `21`; unknown avg `-0.1697` n `1240`
- 24h: commodity avg `-0.0636` n `13`; crypto_alt avg `-0.2467` n `240`; crypto_major avg `-0.0564` n `8`; equity avg `-0.1601` n `170`; fx avg `-0.003` n `6`; index avg `-0.0169` n `27`; metal avg `-0.0122` n `21`; unknown avg `4.9798` n `928`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.118`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0869`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.081`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0777`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0767`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0648`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0609`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0604`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0602`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0551`, n `668`, weak_sample_signal
