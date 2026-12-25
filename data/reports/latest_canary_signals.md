# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T23:07:33.237712+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0041` n `13`; crypto_alt avg `0.2041` n `240`; crypto_major avg `0.2474` n `8`; equity avg `0.0382` n `198`; fx avg `0.0016` n `6`; index avg `-0.0008` n `27`; metal avg `0.0074` n `21`; unknown avg `2.8819` n `1356`
- 1h: commodity avg `-0.0568` n `13`; crypto_alt avg `-0.1074` n `240`; crypto_major avg `-0.1481` n `8`; equity avg `-0.0333` n `198`; fx avg `0.0202` n `6`; index avg `-0.002` n `27`; metal avg `-0.0054` n `21`; unknown avg `6.1268` n `1354`
- 4h: commodity avg `0.0008` n `13`; crypto_alt avg `0.499` n `240`; crypto_major avg `0.7933` n `8`; equity avg `0.073` n `198`; fx avg `0.0304` n `6`; index avg `0.008` n `27`; metal avg `0.0093` n `21`; unknown avg `444.4111` n `1186`
- 24h: commodity avg `0.0924` n `13`; crypto_alt avg `0.0598` n `240`; crypto_major avg `0.9911` n `8`; equity avg `-0.3266` n `198`; fx avg `-0.0069` n `6`; index avg `-0.0541` n `27`; metal avg `0.0933` n `21`; unknown avg `478.7479` n `1110`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1143`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0836`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0821`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0814`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.081`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0809`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0808`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0774`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0771`, n `668`, weak_sample_signal
- market_context_score -> index_forward_1h_return_pct: corr `0.0681`, n `668`, weak_sample_signal
