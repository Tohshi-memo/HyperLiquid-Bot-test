# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T04:22:33.756023+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0337` n `13`; crypto_alt avg `0.0687` n `240`; crypto_major avg `-0.0046` n `8`; equity avg `0.0231` n `198`; fx avg `0.001` n `6`; index avg `0.0042` n `27`; metal avg `0.0013` n `21`; unknown avg `0.2988` n `1368`
- 1h: commodity avg `-0.0319` n `13`; crypto_alt avg `0.1308` n `240`; crypto_major avg `0.0466` n `8`; equity avg `0.0137` n `198`; fx avg `-0.002` n `6`; index avg `0.003` n `27`; metal avg `0.0096` n `21`; unknown avg `-0.7966` n `1338`
- 4h: commodity avg `-0.103` n `13`; crypto_alt avg `-0.0326` n `240`; crypto_major avg `0.1985` n `8`; equity avg `-0.1952` n `198`; fx avg `-0.0236` n `6`; index avg `-0.0072` n `27`; metal avg `-0.0099` n `21`; unknown avg `-1.1345` n `1334`
- 24h: commodity avg `-0.5024` n `13`; crypto_alt avg `2.4084` n `240`; crypto_major avg `2.4746` n `8`; equity avg `0.708` n `198`; fx avg `0.0124` n `6`; index avg `0.0134` n `27`; metal avg `0.0724` n `21`; unknown avg `0.0237` n `1096`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1355`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1139`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1037`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0858`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0848`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0818`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0687`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0665`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0579`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0563`, n `668`, weak_sample_signal
