# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T19:07:26.631985+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0051` n `13`; crypto_alt avg `-0.2755` n `240`; crypto_major avg `-0.3163` n `8`; equity avg `-0.0228` n `206`; fx avg `-0.0018` n `6`; index avg `0.0004` n `27`; metal avg `-0.0034` n `21`; unknown avg `1.3294` n `1351`
- 1h: commodity avg `0.0244` n `13`; crypto_alt avg `-0.2125` n `240`; crypto_major avg `-0.3401` n `8`; equity avg `0.0078` n `206`; fx avg `-0.0034` n `6`; index avg `0.0015` n `27`; metal avg `-0.0061` n `21`; unknown avg `0.6148` n `1319`
- 4h: commodity avg `0.0331` n `13`; crypto_alt avg `-0.4209` n `240`; crypto_major avg `-0.0231` n `8`; equity avg `0.0502` n `203`; fx avg `0.0034` n `6`; index avg `-0.0042` n `27`; metal avg `-0.0118` n `21`; unknown avg `0.0039` n `1285`
- 24h: commodity avg `-0.0635` n `13`; crypto_alt avg `-0.4008` n `240`; crypto_major avg `-0.4346` n `8`; equity avg `-0.1389` n `203`; fx avg `0.0528` n `6`; index avg `-0.0039` n `27`; metal avg `-0.0231` n `21`; unknown avg `113.0335` n `991`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1164`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0952`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0894`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0891`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0881`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0843`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0792`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0783`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0748`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0712`, n `668`, weak_sample_signal
