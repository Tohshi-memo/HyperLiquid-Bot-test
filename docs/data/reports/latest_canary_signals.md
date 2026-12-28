# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T15:52:43.471239+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `4.18` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0113` n `13`; crypto_alt avg `-0.1561` n `240`; crypto_major avg `-0.0623` n `8`; equity avg `-0.2597` n `206`; fx avg `0.0032` n `6`; index avg `-0.027` n `27`; metal avg `-0.0475` n `21`; unknown avg `-0.513` n `1376`
- 1h: commodity avg `-0.1784` n `13`; crypto_alt avg `-0.1242` n `240`; crypto_major avg `0.0942` n `8`; equity avg `0.0057` n `206`; fx avg `-0.0133` n `6`; index avg `0.0196` n `27`; metal avg `0.0352` n `21`; unknown avg `27.609` n `1348`
- 4h: commodity avg `-0.6441` n `13`; crypto_alt avg `0.0144` n `240`; crypto_major avg `0.4422` n `8`; equity avg `0.4307` n `206`; fx avg `-0.0193` n `6`; index avg `0.0533` n `27`; metal avg `-0.0281` n `21`; unknown avg `28.4031` n `1334`
- 24h: commodity avg `-0.9117` n `13`; crypto_alt avg `-3.4943` n `240`; crypto_major avg `-2.6676` n `8`; equity avg `-1.8219` n `206`; fx avg `0.0871` n `6`; index avg `-0.1114` n `27`; metal avg `-0.4688` n `21`; unknown avg `38.8106` n `993`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1715`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1235`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.119`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.111`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1099`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1032`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0932`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0918`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.0861`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0852`, n `668`, weak_sample_signal
