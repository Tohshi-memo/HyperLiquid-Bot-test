# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T14:52:48.565329+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0665` n `13`; crypto_alt avg `-0.0577` n `240`; crypto_major avg `-0.1549` n `8`; equity avg `-0.4503` n `188`; fx avg `-0.004` n `6`; index avg `-0.0309` n `27`; metal avg `0.107` n `21`; unknown avg `-0.1535` n `1364`
- 1h: commodity avg `-0.1352` n `13`; crypto_alt avg `0.3765` n `240`; crypto_major avg `0.3718` n `8`; equity avg `-0.0415` n `188`; fx avg `-0.0085` n `6`; index avg `0.0239` n `27`; metal avg `0.2422` n `21`; unknown avg `0.1394` n `1342`
- 4h: commodity avg `0.3269` n `13`; crypto_alt avg `-0.5776` n `240`; crypto_major avg `-0.5994` n `8`; equity avg `-0.574` n `188`; fx avg `0.0198` n `6`; index avg `-0.0249` n `27`; metal avg `0.1987` n `21`; unknown avg `-0.0696` n `1226`
- 24h: commodity avg `0.8273` n `13`; crypto_alt avg `-0.9249` n `240`; crypto_major avg `-0.0552` n `8`; equity avg `-2.3184` n `188`; fx avg `0.0409` n `6`; index avg `-0.2194` n `27`; metal avg `-0.2191` n `21`; unknown avg `-0.1338` n `992`

## Correlations

- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1149`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1064`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1046`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0737`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0724`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0681`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.066`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0641`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0615`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `0.059`, n `668`, weak_sample_signal
