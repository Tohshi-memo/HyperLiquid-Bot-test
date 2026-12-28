# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T13:37:40.265176+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `4.2` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0496` n `13`; crypto_alt avg `0.0531` n `240`; crypto_major avg `0.3599` n `8`; equity avg `0.1303` n `206`; fx avg `-0.0134` n `6`; index avg `0.0137` n `27`; metal avg `0.0271` n `21`; unknown avg `0.229` n `1378`
- 1h: commodity avg `0.0379` n `13`; crypto_alt avg `0.1755` n `240`; crypto_major avg `0.7445` n `8`; equity avg `0.447` n `206`; fx avg `0.0093` n `6`; index avg `0.0422` n `27`; metal avg `0.0104` n `21`; unknown avg `2.2225` n `1354`
- 4h: commodity avg `-0.0413` n `13`; crypto_alt avg `0.4099` n `240`; crypto_major avg `0.7855` n `8`; equity avg `0.4401` n `206`; fx avg `-0.0251` n `6`; index avg `0.0194` n `27`; metal avg `-0.066` n `21`; unknown avg `277.6177` n `1272`
- 24h: commodity avg `-0.3588` n `13`; crypto_alt avg `-2.5956` n `240`; crypto_major avg `-1.2415` n `8`; equity avg `-1.8219` n `206`; fx avg `0.1093` n `6`; index avg `-0.1184` n `27`; metal avg `-0.4479` n `21`; unknown avg `354.7239` n `999`

## Correlations

- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.119`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1066`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1022`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.096`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0908`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0886`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.0819`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0816`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0782`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0705`, n `668`, weak_sample_signal
