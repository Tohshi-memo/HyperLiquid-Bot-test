# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T23:37:31.290416+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0068` n `13`; crypto_alt avg `-0.0111` n `240`; crypto_major avg `-0.0829` n `8`; equity avg `-0.1684` n `196`; fx avg `-0.0015` n `6`; index avg `-0.0313` n `27`; metal avg `-0.0477` n `21`; unknown avg `2.5119` n `1364`
- 1h: commodity avg `-0.0448` n `13`; crypto_alt avg `-0.2428` n `240`; crypto_major avg `-0.2462` n `8`; equity avg `-0.1222` n `196`; fx avg `-0.0042` n `6`; index avg `-0.0228` n `27`; metal avg `-0.0201` n `21`; unknown avg `40.6336` n `1348`
- 4h: commodity avg `-0.0291` n `13`; crypto_alt avg `0.3258` n `240`; crypto_major avg `-0.004` n `8`; equity avg `0.6246` n `196`; fx avg `-0.0131` n `6`; index avg `0.0861` n `27`; metal avg `0.1453` n `21`; unknown avg `48.1509` n `1162`
- 24h: commodity avg `-0.7976` n `13`; crypto_alt avg `-0.4435` n `240`; crypto_major avg `-1.5628` n `8`; equity avg `1.5011` n `196`; fx avg `-0.0809` n `6`; index avg `0.2037` n `27`; metal avg `0.3112` n `21`; unknown avg `2.5719` n `1102`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1367`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1072`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.102`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1011`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0941`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0894`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0833`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0793`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0775`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0735`, n `668`, weak_sample_signal
