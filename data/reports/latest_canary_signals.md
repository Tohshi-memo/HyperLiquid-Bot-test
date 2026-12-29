# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T00:07:40.638182+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.25` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0294` n `13`; crypto_alt avg `-0.2911` n `240`; crypto_major avg `-0.2512` n `8`; equity avg `0.099` n `206`; fx avg `-0.0084` n `6`; index avg `0.0227` n `27`; metal avg `0.0309` n `21`; unknown avg `0.1631` n `1356`
- 1h: commodity avg `-0.0389` n `13`; crypto_alt avg `0.6167` n `240`; crypto_major avg `0.4827` n `8`; equity avg `0.286` n `206`; fx avg `-0.0112` n `6`; index avg `0.0232` n `27`; metal avg `0.1039` n `21`; unknown avg `0.4205` n `1356`
- 4h: commodity avg `-0.1324` n `13`; crypto_alt avg `1.0333` n `240`; crypto_major avg `0.6245` n `8`; equity avg `0.4425` n `206`; fx avg `-0.0121` n `6`; index avg `0.0327` n `27`; metal avg `0.1034` n `21`; unknown avg `0.558` n `1182`
- 24h: commodity avg `-0.4684` n `13`; crypto_alt avg `-0.831` n `240`; crypto_major avg `-0.4899` n `8`; equity avg `-0.3572` n `206`; fx avg `0.0235` n `6`; index avg `0.0404` n `27`; metal avg `-0.0627` n `21`; unknown avg `6.953` n `937`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1382`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.119`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1164`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1064`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0974`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0969`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0965`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.091`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0879`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0839`, n `668`, weak_sample_signal
