# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T14:52:33.125337+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0309` n `13`; crypto_alt avg `0.4848` n `240`; crypto_major avg `0.8986` n `8`; equity avg `0.2231` n `198`; fx avg `-0.0014` n `6`; index avg `0.0126` n `27`; metal avg `0.0202` n `21`; unknown avg `2.9079` n `1368`
- 1h: commodity avg `-0.1031` n `13`; crypto_alt avg `0.7339` n `240`; crypto_major avg `0.8004` n `8`; equity avg `0.5591` n `198`; fx avg `0.0148` n `6`; index avg `0.0398` n `27`; metal avg `-0.0335` n `21`; unknown avg `3.0833` n `1344`
- 4h: commodity avg `-0.2512` n `13`; crypto_alt avg `0.8686` n `240`; crypto_major avg `0.9651` n `8`; equity avg `0.557` n `198`; fx avg `0.0434` n `6`; index avg `0.0647` n `27`; metal avg `-0.0746` n `21`; unknown avg `6.263` n `1334`
- 24h: commodity avg `-0.4385` n `13`; crypto_alt avg `3.7525` n `240`; crypto_major avg `4.7008` n `8`; equity avg `2.359` n `197`; fx avg `0.0652` n `6`; index avg `0.1572` n `27`; metal avg `0.704` n `21`; unknown avg `27.2747` n `1075`

## Correlations

- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1296`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1289`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.1069`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0957`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0955`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0761`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0756`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0748`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0727`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0711`, n `668`, weak_sample_signal
