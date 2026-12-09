# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T16:22:29.151880+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `4.97` - Polymarket crypto volume is unusually high.
- 4h_commodity_crypto_divergence: score `2.8725` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `2.7163` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0237` n `13`; crypto_alt avg `-0.1899` n `240`; crypto_major avg `-0.1209` n `8`; equity avg `-0.1703` n `169`; fx avg `-0.0037` n `6`; index avg `-0.0226` n `27`; metal avg `-0.0231` n `21`; unknown avg `0.3894` n `1264`
- 1h: commodity avg `-0.2461` n `13`; crypto_alt avg `-0.3804` n `240`; crypto_major avg `-0.4573` n `8`; equity avg `-0.2074` n `169`; fx avg `-0.0354` n `6`; index avg `-0.0208` n `27`; metal avg `-0.1645` n `21`; unknown avg `1.0951` n `1244`
- 4h: commodity avg `0.0569` n `13`; crypto_alt avg `2.0015` n `240`; crypto_major avg `2.9294` n `8`; equity avg `3.1227` n `169`; fx avg `-0.0075` n `6`; index avg `0.2124` n `27`; metal avg `0.2131` n `21`; unknown avg `3.9508` n `1242`
- 24h: commodity avg `-0.1947` n `13`; crypto_alt avg `1.4402` n `240`; crypto_major avg `5.8425` n `8`; equity avg `3.1823` n `169`; fx avg `0.0979` n `6`; index avg `0.2215` n `27`; metal avg `0.2637` n `21`; unknown avg `72.9744` n `1078`

## Correlations

- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1581`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1236`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1084`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1044`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.098`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.097`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0867`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.086`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0846`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0811`, n `668`, weak_sample_signal
