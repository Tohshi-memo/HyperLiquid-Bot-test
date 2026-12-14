# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T10:37:25.259500+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0586` n `13`; crypto_alt avg `-0.0584` n `240`; crypto_major avg `0.0949` n `8`; equity avg `-0.1333` n `169`; fx avg `0.0095` n `6`; index avg `-0.0061` n `27`; metal avg `-0.0193` n `21`; unknown avg `0.0387` n `1277`
- 1h: commodity avg `0.1205` n `13`; crypto_alt avg `-0.0797` n `240`; crypto_major avg `0.1587` n `8`; equity avg `-0.6148` n `169`; fx avg `0.0179` n `6`; index avg `-0.0671` n `27`; metal avg `-0.1563` n `21`; unknown avg `0.0981` n `1263`
- 4h: commodity avg `-0.1042` n `13`; crypto_alt avg `-0.9033` n `240`; crypto_major avg `-0.9823` n `8`; equity avg `-0.5531` n `169`; fx avg `0.0497` n `6`; index avg `-0.0578` n `27`; metal avg `-0.3681` n `21`; unknown avg `284.0694` n `1063`
- 24h: commodity avg `0.2288` n `13`; crypto_alt avg `-0.4882` n `240`; crypto_major avg `-0.747` n `8`; equity avg `-1.22` n `169`; fx avg `0.0319` n `6`; index avg `-0.1008` n `27`; metal avg `-0.6867` n `21`; unknown avg `0.5973` n `982`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1695`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1165`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1156`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1129`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1125`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.102`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1006`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.095`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0842`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0792`, n `668`, weak_sample_signal
