# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T14:22:56.602601+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.85` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0136` n `13`; crypto_alt avg `-0.2653` n `240`; crypto_major avg `-0.4137` n `8`; equity avg `-0.1458` n `212`; fx avg `-0.0083` n `6`; index avg `-0.0186` n `27`; metal avg `-0.0328` n `21`; unknown avg `1.8008` n `1558`
- 1h: commodity avg `0.0262` n `13`; crypto_alt avg `-0.365` n `240`; crypto_major avg `-0.769` n `8`; equity avg `-0.2872` n `212`; fx avg `-0.0081` n `6`; index avg `-0.0317` n `27`; metal avg `-0.0701` n `21`; unknown avg `1.1388` n `1532`
- 4h: commodity avg `0.3495` n `13`; crypto_alt avg `-0.1354` n `240`; crypto_major avg `-0.8041` n `8`; equity avg `-0.2219` n `212`; fx avg `-0.013` n `6`; index avg `-0.0162` n `27`; metal avg `-0.0058` n `21`; unknown avg `11.1785` n `1503`
- 24h: commodity avg `3.0195` n `13`; crypto_alt avg `-5.3704` n `240`; crypto_major avg `-5.1553` n `8`; equity avg `-2.4244` n `212`; fx avg `-0.0547` n `6`; index avg `-0.3494` n `27`; metal avg `-0.1912` n `21`; unknown avg `7.0114` n `1057`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.3244`, n `668`, moderate_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1981`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1924`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.1837`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1707`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1448`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1416`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1234`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1093`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.108`, n `668`, weak_sample_signal
