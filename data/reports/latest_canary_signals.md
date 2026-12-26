# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T18:07:31.175663+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0026` n `13`; crypto_alt avg `0.1054` n `240`; crypto_major avg `0.3606` n `8`; equity avg `-0.0076` n `206`; fx avg `0.0008` n `6`; index avg `0.0021` n `27`; metal avg `0.0049` n `21`; unknown avg `2.3753` n `1341`
- 1h: commodity avg `-0.0042` n `13`; crypto_alt avg `0.0554` n `240`; crypto_major avg `0.2932` n `8`; equity avg `0.0078` n `206`; fx avg `0.0023` n `6`; index avg `-0.0014` n `27`; metal avg `-0.0067` n `21`; unknown avg `2.0734` n `1343`
- 4h: commodity avg `0.0139` n `13`; crypto_alt avg `-0.1371` n `240`; crypto_major avg `0.2213` n `8`; equity avg `0.0407` n `203`; fx avg `0.0118` n `6`; index avg `-0.0069` n `27`; metal avg `-0.0` n `21`; unknown avg `1.2941` n `1319`
- 24h: commodity avg `-0.0575` n `13`; crypto_alt avg `0.0787` n `240`; crypto_major avg `0.2687` n `8`; equity avg `-0.1496` n `203`; fx avg `0.0534` n `6`; index avg `-0.0027` n `27`; metal avg `-0.0037` n `21`; unknown avg `113.9064` n `1023`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1159`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0962`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0895`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0878`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0874`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.085`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0801`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0774`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0751`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0698`, n `668`, weak_sample_signal
