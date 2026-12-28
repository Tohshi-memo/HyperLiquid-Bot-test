# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T16:59:41.907808+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `4.32` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0377` n `13`; crypto_alt avg `0.2877` n `240`; crypto_major avg `0.4772` n `8`; equity avg `0.2121` n `206`; fx avg `-0.0088` n `6`; index avg `0.0235` n `27`; metal avg `0.0372` n `21`; unknown avg `2.3516` n `1368`
- 1h: commodity avg `-0.0947` n `13`; crypto_alt avg `-0.2711` n `240`; crypto_major avg `0.1233` n `8`; equity avg `0.2068` n `206`; fx avg `-0.021` n `6`; index avg `0.0276` n `27`; metal avg `-0.0265` n `21`; unknown avg `69.023` n `1300`
- 4h: commodity avg `-0.5855` n `13`; crypto_alt avg `-0.331` n `240`; crypto_major avg `0.3023` n `8`; equity avg `0.7584` n `206`; fx avg `-0.0545` n `6`; index avg `0.0789` n `27`; metal avg `-0.0495` n `21`; unknown avg `67.8703` n `1298`
- 24h: commodity avg `-1.003` n `13`; crypto_alt avg `-3.6088` n `240`; crypto_major avg `-2.4126` n `8`; equity avg `-1.571` n `206`; fx avg `0.058` n `6`; index avg `-0.0774` n `27`; metal avg `-0.4976` n `21`; unknown avg `23.5225` n `987`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.187`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1361`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1244`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.122`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1125`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1109`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1061`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0961`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0951`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0948`, n `668`, weak_sample_signal
