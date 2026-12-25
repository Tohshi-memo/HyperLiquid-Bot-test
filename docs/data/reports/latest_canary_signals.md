# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T18:52:32.111075+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0046` n `13`; crypto_alt avg `-0.0105` n `240`; crypto_major avg `-0.0139` n `8`; equity avg `-0.0045` n `198`; fx avg `-0.0007` n `6`; index avg `-0.0017` n `27`; metal avg `-0.0068` n `21`; unknown avg `-0.3016` n `1374`
- 1h: commodity avg `-0.1196` n `13`; crypto_alt avg `0.1937` n `240`; crypto_major avg `0.3547` n `8`; equity avg `0.0339` n `198`; fx avg `-0.0005` n `6`; index avg `0.0026` n `27`; metal avg `-0.0033` n `21`; unknown avg `-0.0808` n `1356`
- 4h: commodity avg `-0.1153` n `13`; crypto_alt avg `-0.2458` n `240`; crypto_major avg `-0.0864` n `8`; equity avg `0.0392` n `198`; fx avg `-0.0055` n `6`; index avg `0.0058` n `27`; metal avg `0.0342` n `21`; unknown avg `8.7063` n `1342`
- 24h: commodity avg `-0.0256` n `13`; crypto_alt avg `0.3064` n `240`; crypto_major avg `1.3382` n `8`; equity avg `-0.1063` n `198`; fx avg `-0.0432` n `6`; index avg `-0.0471` n `27`; metal avg `0.0977` n `21`; unknown avg `3.661` n `1118`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1031`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0901`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0835`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0827`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0776`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0767`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0739`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0733`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0689`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0681`, n `668`, weak_sample_signal
