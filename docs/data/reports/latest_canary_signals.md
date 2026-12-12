# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T18:07:25.748955+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0081` n `13`; crypto_alt avg `0.0101` n `240`; crypto_major avg `-0.0612` n `8`; equity avg `-0.0041` n `169`; fx avg `0.0112` n `6`; index avg `-0.0019` n `27`; metal avg `0.0045` n `21`; unknown avg `0.2444` n `1244`
- 1h: commodity avg `-0.0906` n `13`; crypto_alt avg `0.0336` n `240`; crypto_major avg `-0.0713` n `8`; equity avg `-0.0429` n `169`; fx avg `0.009` n `6`; index avg `-0.0068` n `27`; metal avg `-0.0016` n `21`; unknown avg `0.4945` n `1238`
- 4h: commodity avg `0.0455` n `13`; crypto_alt avg `0.4586` n `240`; crypto_major avg `-0.3316` n `8`; equity avg `-0.0116` n `169`; fx avg `0.0046` n `6`; index avg `-0.0117` n `27`; metal avg `0.0179` n `21`; unknown avg `0.2567` n `1215`
- 24h: commodity avg `-0.306` n `13`; crypto_alt avg `-0.3926` n `240`; crypto_major avg `1.2328` n `8`; equity avg `0.1202` n `169`; fx avg `-0.0073` n `6`; index avg `-0.0499` n `27`; metal avg `0.0895` n `21`; unknown avg `0.4633` n `1077`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1634`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1168`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1107`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1095`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1074`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0967`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.095`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.092`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0865`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0846`, n `668`, weak_sample_signal
