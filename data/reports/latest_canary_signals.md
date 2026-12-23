# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T12:22:31.310086+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0104` n `13`; crypto_alt avg `0.076` n `240`; crypto_major avg `0.1984` n `8`; equity avg `0.0074` n `188`; fx avg `-0.0069` n `6`; index avg `-0.0093` n `27`; metal avg `-0.011` n `21`; unknown avg `0.0729` n `1376`
- 1h: commodity avg `0.0435` n `13`; crypto_alt avg `0.079` n `240`; crypto_major avg `0.2376` n `8`; equity avg `-0.0969` n `188`; fx avg `-0.0022` n `6`; index avg `-0.0138` n `27`; metal avg `-0.05` n `21`; unknown avg `-0.296` n `1346`
- 4h: commodity avg `-0.204` n `13`; crypto_alt avg `-0.0064` n `240`; crypto_major avg `0.0808` n `8`; equity avg `0.0483` n `188`; fx avg `-0.0021` n `6`; index avg `0.0049` n `27`; metal avg `0.127` n `21`; unknown avg `0.0642` n `1328`
- 24h: commodity avg `-0.5278` n `13`; crypto_alt avg `1.7652` n `240`; crypto_major avg `2.7651` n `8`; equity avg `-0.0762` n `188`; fx avg `-0.0721` n `6`; index avg `0.0868` n `27`; metal avg `0.2042` n `21`; unknown avg `2.9151` n `1118`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1736`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1077`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0904`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0809`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0808`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0776`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0728`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0593`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `-0.0584`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0547`, n `668`, weak_sample_signal
