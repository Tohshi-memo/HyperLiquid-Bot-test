# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T18:52:24.048792+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0161` n `13`; crypto_alt avg `-0.0475` n `240`; crypto_major avg `-0.0368` n `8`; equity avg `-0.0204` n `169`; fx avg `0.0056` n `6`; index avg `-0.0025` n `27`; metal avg `0.0054` n `21`; unknown avg `0.5333` n `1275`
- 1h: commodity avg `-0.0478` n `13`; crypto_alt avg `0.2283` n `240`; crypto_major avg `0.1398` n `8`; equity avg `0.0473` n `169`; fx avg `0.0131` n `6`; index avg `0.0071` n `27`; metal avg `0.0076` n `21`; unknown avg `-0.2036` n `1263`
- 4h: commodity avg `-0.0676` n `13`; crypto_alt avg `0.0135` n `240`; crypto_major avg `0.2209` n `8`; equity avg `-0.0675` n `169`; fx avg `0.0039` n `6`; index avg `-0.0037` n `27`; metal avg `0.0091` n `21`; unknown avg `199.4708` n `1213`
- 24h: commodity avg `-0.0465` n `13`; crypto_alt avg `0.4887` n `240`; crypto_major avg `1.1707` n `8`; equity avg `0.1752` n `169`; fx avg `0.0152` n `6`; index avg `0.0205` n `27`; metal avg `0.0281` n `21`; unknown avg `4.4808` n `1060`

## Correlations

- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1467`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.146`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.131`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1139`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.1072`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1046`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1034`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0983`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.0974`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0905`, n `668`, weak_sample_signal
