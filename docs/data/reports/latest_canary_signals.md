# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T20:52:54.896262+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- risk_on_context: score `70.0` - Risk-on score is high; shorts need stricter confirmation.

## Class Returns

- 15m: commodity avg `-0.0078` n `13`; crypto_alt avg `-0.4007` n `240`; crypto_major avg `-0.5515` n `8`; equity avg `-0.0522` n `206`; fx avg `-0.0031` n `6`; index avg `-0.0033` n `27`; metal avg `-0.0453` n `21`; unknown avg `3.7294` n `1373`
- 1h: commodity avg `-0.0141` n `13`; crypto_alt avg `-0.6968` n `240`; crypto_major avg `-0.7439` n `8`; equity avg `-0.1381` n `206`; fx avg `0.0016` n `6`; index avg `-0.0078` n `27`; metal avg `-0.0675` n `21`; unknown avg `13.0498` n `1325`
- 4h: commodity avg `-0.0257` n `13`; crypto_alt avg `-0.4818` n `240`; crypto_major avg `-0.0242` n `8`; equity avg `-0.1058` n `206`; fx avg `0.0138` n `6`; index avg `0.001` n `27`; metal avg `0.0287` n `21`; unknown avg `29.702` n `1303`
- 24h: commodity avg `-0.1028` n `13`; crypto_alt avg `-0.3578` n `240`; crypto_major avg `0.1178` n `8`; equity avg `0.1094` n `206`; fx avg `-0.016` n `6`; index avg `0.0143` n `27`; metal avg `0.1103` n `21`; unknown avg `167.5676` n `1035`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1202`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1055`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1033`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1016`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0993`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0985`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0943`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0918`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0828`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0789`, n `668`, weak_sample_signal
