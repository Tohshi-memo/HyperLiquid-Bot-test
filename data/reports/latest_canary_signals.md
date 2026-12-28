# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T02:37:31.679446+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.66` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.135` n `13`; crypto_alt avg `-0.0628` n `240`; crypto_major avg `-0.0813` n `8`; equity avg `0.1844` n `206`; fx avg `0.0068` n `6`; index avg `0.0317` n `27`; metal avg `0.0193` n `21`; unknown avg `0.6963` n `1368`
- 1h: commodity avg `0.1404` n `13`; crypto_alt avg `-0.1599` n `240`; crypto_major avg `-0.4405` n `8`; equity avg `0.453` n `206`; fx avg `-0.0603` n `6`; index avg `0.0484` n `27`; metal avg `-0.1693` n `21`; unknown avg `1.0941` n `1343`
- 4h: commodity avg `-0.2806` n `13`; crypto_alt avg `-0.8751` n `240`; crypto_major avg `-1.0463` n `8`; equity avg `-0.7523` n `206`; fx avg `0.0064` n `6`; index avg `-0.1097` n `27`; metal avg `-0.3194` n `21`; unknown avg `1.3547` n `1311`
- 24h: commodity avg `-0.3633` n `13`; crypto_alt avg `-1.3689` n `240`; crypto_major avg `-0.7924` n `8`; equity avg `-0.5091` n `206`; fx avg `0.0303` n `6`; index avg `-0.064` n `27`; metal avg `-0.2823` n `21`; unknown avg `173.4814` n `997`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.1196`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1183`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1142`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1091`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1045`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1018`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0857`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0829`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0811`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0793`, n `668`, weak_sample_signal
