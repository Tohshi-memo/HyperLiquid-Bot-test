# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T19:08:02.062864+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.0886` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0416` n `13`; crypto_alt avg `-0.0276` n `240`; crypto_major avg `-0.1719` n `8`; equity avg `-0.1277` n `206`; fx avg `-0.0004` n `6`; index avg `-0.0031` n `27`; metal avg `-0.0453` n `21`; unknown avg `7.8154` n `1430`
- 1h: commodity avg `-0.1658` n `13`; crypto_alt avg `-0.2228` n `240`; crypto_major avg `-0.3236` n `8`; equity avg `-0.2992` n `206`; fx avg `0.0047` n `6`; index avg `-0.0269` n `27`; metal avg `-0.0831` n `21`; unknown avg `3.3542` n `1356`
- 4h: commodity avg `-0.533` n `13`; crypto_alt avg `-0.5415` n `240`; crypto_major avg `-1.172` n `8`; equity avg `-1.1387` n `206`; fx avg `-0.1177` n `6`; index avg `-0.0834` n `27`; metal avg `-0.3692` n `21`; unknown avg `18.008` n `1338`
- 24h: commodity avg `-0.3916` n `13`; crypto_alt avg `0.4024` n `240`; crypto_major avg `-1.5628` n `8`; equity avg `-0.6577` n `206`; fx avg `-0.173` n `6`; index avg `-0.0629` n `27`; metal avg `-0.2493` n `21`; unknown avg `3.2748` n `1118`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1352`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.135`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.13`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1182`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1175`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.102`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0948`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0882`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0858`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0848`, n `668`, weak_sample_signal
