# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T13:52:28.361508+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0281` n `13`; crypto_alt avg `-0.0769` n `240`; crypto_major avg `-0.149` n `8`; equity avg `-0.0083` n `198`; fx avg `0.0036` n `6`; index avg `-0.0002` n `27`; metal avg `0.0086` n `21`; unknown avg `3.1074` n `1362`
- 1h: commodity avg `-0.0568` n `13`; crypto_alt avg `0.0662` n `240`; crypto_major avg `0.2096` n `8`; equity avg `0.0669` n `198`; fx avg `0.0065` n `6`; index avg `0.0183` n `27`; metal avg `0.075` n `21`; unknown avg `4.0108` n `1348`
- 4h: commodity avg `-0.077` n `13`; crypto_alt avg `0.0082` n `240`; crypto_major avg `-0.0642` n `8`; equity avg `-0.0047` n `198`; fx avg `0.0342` n `6`; index avg `0.0208` n `27`; metal avg `-0.0406` n `21`; unknown avg `321.5057` n `1334`
- 24h: commodity avg `-0.5586` n `13`; crypto_alt avg `2.6904` n `240`; crypto_major avg `3.3629` n `8`; equity avg `2.492` n `197`; fx avg `0.0285` n `6`; index avg `0.1842` n `27`; metal avg `0.7856` n `21`; unknown avg `28.9587` n `1075`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1285`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1243`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1024`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1017`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.097`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.093`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0827`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0807`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0783`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0763`, n `668`, weak_sample_signal
