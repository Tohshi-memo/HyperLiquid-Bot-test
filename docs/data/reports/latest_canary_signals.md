# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T21:22:27.277318+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.74` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0349` n `13`; crypto_alt avg `0.1621` n `240`; crypto_major avg `0.2324` n `8`; equity avg `0.0103` n `206`; fx avg `0.007` n `6`; index avg `0.0001` n `27`; metal avg `0.0107` n `21`; unknown avg `0.9989` n `1374`
- 1h: commodity avg `-0.1089` n `13`; crypto_alt avg `0.1686` n `240`; crypto_major avg `0.1381` n `8`; equity avg `0.1489` n `206`; fx avg `0.0097` n `6`; index avg `0.015` n `27`; metal avg `-0.0074` n `21`; unknown avg `0.8503` n `1208`
- 4h: commodity avg `0.0746` n `13`; crypto_alt avg `0.4875` n `240`; crypto_major avg `0.2918` n `8`; equity avg `0.6744` n `206`; fx avg `0.0283` n `6`; index avg `0.0644` n `27`; metal avg `0.0755` n `21`; unknown avg `1.464` n `1190`
- 24h: commodity avg `-0.8641` n `13`; crypto_alt avg `-2.5834` n `240`; crypto_major avg `-1.7264` n `8`; equity avg `-0.8106` n `206`; fx avg `0.0765` n `6`; index avg `-0.0219` n `27`; metal avg `-0.4311` n `21`; unknown avg `11.2532` n `943`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.133`, n `669`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1208`, n `669`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1125`, n `669`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.11`, n `669`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1054`, n `669`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0995`, n `669`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0993`, n `669`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0983`, n `669`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0951`, n `669`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0945`, n `669`, weak_sample_signal
