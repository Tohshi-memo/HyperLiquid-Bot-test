# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T05:37:48.716132+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.55` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0054` n `13`; crypto_alt avg `-0.0995` n `240`; crypto_major avg `0.1173` n `8`; equity avg `0.0092` n `206`; fx avg `-0.0015` n `6`; index avg `-0.0006` n `27`; metal avg `0.0133` n `21`; unknown avg `0.0393` n `1406`
- 1h: commodity avg `0.0354` n `13`; crypto_alt avg `-0.0736` n `240`; crypto_major avg `0.1026` n `8`; equity avg `0.1165` n `206`; fx avg `-0.0367` n `6`; index avg `0.0291` n `27`; metal avg `-0.035` n `21`; unknown avg `-0.0826` n `1376`
- 4h: commodity avg `0.1056` n `13`; crypto_alt avg `0.6453` n `240`; crypto_major avg `0.4358` n `8`; equity avg `0.3207` n `206`; fx avg `-0.082` n `6`; index avg `0.04` n `27`; metal avg `0.0041` n `21`; unknown avg `6.4009` n `1356`
- 24h: commodity avg `-0.3082` n `13`; crypto_alt avg `1.0536` n `240`; crypto_major avg `0.9999` n `8`; equity avg `1.1942` n `206`; fx avg `-0.067` n `6`; index avg `0.1599` n `27`; metal avg `0.2116` n `21`; unknown avg `338.0473` n `938`

## Correlations

- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.139`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.1382`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1269`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1082`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.108`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1034`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.095`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0945`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0906`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0858`, n `668`, weak_sample_signal
