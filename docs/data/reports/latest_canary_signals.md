# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T19:52:42.764981+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.77` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0064` n `13`; crypto_alt avg `0.0321` n `240`; crypto_major avg `0.0557` n `8`; equity avg `0.0144` n `206`; fx avg `-0.0015` n `6`; index avg `-0.0068` n `27`; metal avg `0.0163` n `21`; unknown avg `-0.1776` n `1372`
- 1h: commodity avg `0.0151` n `13`; crypto_alt avg `0.0182` n `240`; crypto_major avg `0.2416` n `8`; equity avg `0.232` n `206`; fx avg `0.0082` n `6`; index avg `0.0233` n `27`; metal avg `0.0713` n `21`; unknown avg `0.2487` n `1342`
- 4h: commodity avg `0.0527` n `13`; crypto_alt avg `-0.2366` n `240`; crypto_major avg `0.0332` n `8`; equity avg `0.6184` n `206`; fx avg `-0.007` n `6`; index avg `0.0656` n `27`; metal avg `0.0371` n `21`; unknown avg `58.5876` n `1298`
- 24h: commodity avg `-0.8499` n `13`; crypto_alt avg `-3.7803` n `240`; crypto_major avg `-3.2011` n `8`; equity avg `-1.1929` n `206`; fx avg `0.0597` n `6`; index avg `-0.0486` n `27`; metal avg `-0.5297` n `21`; unknown avg `238.1065` n `989`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1256`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.125`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1205`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1146`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1124`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1124`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1046`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0958`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0932`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.0903`, n `668`, weak_sample_signal
