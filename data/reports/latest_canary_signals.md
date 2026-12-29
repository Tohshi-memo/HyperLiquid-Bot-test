# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T03:07:35.376642+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.36` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0061` n `13`; crypto_alt avg `0.1302` n `240`; crypto_major avg `0.1112` n `8`; equity avg `0.0813` n `206`; fx avg `0.0092` n `6`; index avg `0.0004` n `27`; metal avg `0.0051` n `21`; unknown avg `1.4559` n `1376`
- 1h: commodity avg `0.074` n `13`; crypto_alt avg `0.6104` n `240`; crypto_major avg `0.3372` n `8`; equity avg `0.2627` n `206`; fx avg `0.0044` n `6`; index avg `0.0271` n `27`; metal avg `0.119` n `21`; unknown avg `5.6246` n `1380`
- 4h: commodity avg `0.1877` n `13`; crypto_alt avg `1.12` n `240`; crypto_major avg `0.5212` n `8`; equity avg `0.4184` n `206`; fx avg `-0.0354` n `6`; index avg `0.0359` n `27`; metal avg `0.2376` n `21`; unknown avg `0.1563` n `1356`
- 24h: commodity avg `-0.3373` n `13`; crypto_alt avg `0.4867` n `240`; crypto_major avg `0.3001` n `8`; equity avg `0.2831` n `206`; fx avg `0.023` n `6`; index avg `0.0888` n `27`; metal avg `0.2267` n `21`; unknown avg `336.5124` n `940`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.124`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1186`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.1134`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1079`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.101`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0987`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0978`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0954`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0953`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0903`, n `668`, weak_sample_signal
