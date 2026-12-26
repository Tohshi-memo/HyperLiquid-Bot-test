# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T12:37:28.744336+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0003` n `13`; crypto_alt avg `-0.1449` n `240`; crypto_major avg `-0.0509` n `8`; equity avg `-0.0113` n `198`; fx avg `0.0008` n `6`; index avg `0.0009` n `27`; metal avg `0.0003` n `21`; unknown avg `0.0214` n `1370`
- 1h: commodity avg `-0.0042` n `13`; crypto_alt avg `-0.1655` n `240`; crypto_major avg `-0.071` n `8`; equity avg `-0.0161` n `198`; fx avg `-0.0001` n `6`; index avg `0.0007` n `27`; metal avg `-0.002` n `21`; unknown avg `0.4516` n `1340`
- 4h: commodity avg `-0.0088` n `13`; crypto_alt avg `-0.2813` n `240`; crypto_major avg `0.0859` n `8`; equity avg `0.0198` n `198`; fx avg `-0.0068` n `6`; index avg `0.0054` n `27`; metal avg `0.0098` n `21`; unknown avg `8.9027` n `1334`
- 24h: commodity avg `-0.1046` n `13`; crypto_alt avg `-1.723` n `240`; crypto_major avg `-2.2945` n `8`; equity avg `-0.3084` n `198`; fx avg `0.0263` n `6`; index avg `-0.0318` n `27`; metal avg `-0.006` n `21`; unknown avg `10.2312` n `1042`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1181`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0898`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0898`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0861`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0829`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0818`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0745`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0707`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0683`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0661`, n `668`, weak_sample_signal
