# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T20:07:30.950659+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0201` n `13`; crypto_alt avg `0.0621` n `239`; crypto_major avg `-0.1056` n `8`; equity avg `-0.1625` n `168`; fx avg `0.0065` n `6`; index avg `-0.0158` n `27`; metal avg `-0.0389` n `21`; unknown avg `6.3044` n `1247`
- 1h: commodity avg `-0.1087` n `13`; crypto_alt avg `-0.3441` n `239`; crypto_major avg `-0.2317` n `8`; equity avg `-0.0738` n `168`; fx avg `-0.0022` n `6`; index avg `-0.0134` n `27`; metal avg `-0.0427` n `21`; unknown avg `4.2586` n `1253`
- 4h: commodity avg `-0.5533` n `13`; crypto_alt avg `-0.0526` n `239`; crypto_major avg `-0.5727` n `8`; equity avg `0.371` n `168`; fx avg `0.0095` n `6`; index avg `0.0466` n `27`; metal avg `-0.0554` n `21`; unknown avg `1.7736` n `1247`
- 24h: commodity avg `-0.47` n `13`; crypto_alt avg `-1.3983` n `239`; crypto_major avg `-2.1124` n `8`; equity avg `1.5951` n `168`; fx avg `-0.2444` n `6`; index avg `0.2189` n `27`; metal avg `-0.4897` n `21`; unknown avg `31.2027` n `1027`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.1054`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0969`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0837`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0827`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0807`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0763`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0744`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.0671`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0651`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0476`, n `668`, weak_sample_signal
