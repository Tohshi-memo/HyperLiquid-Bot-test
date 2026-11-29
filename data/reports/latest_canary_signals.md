# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T06:52:22.514889+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- news_risk_spike: score `73.45` - News risk is high; compare crypto drawdown vs metal/index behavior.

## Class Returns

- 15m: commodity avg `-0.0079` n `13`; crypto_alt avg `-0.0489` n `239`; crypto_major avg `-0.0751` n `8`; equity avg `0.0283` n `168`; fx avg `-0.0046` n `6`; index avg `0.0062` n `27`; metal avg `-0.0104` n `20`; unknown avg `0.4691` n `1266`
- 1h: commodity avg `-0.0379` n `13`; crypto_alt avg `-0.2394` n `239`; crypto_major avg `-0.1476` n `8`; equity avg `0.1516` n `168`; fx avg `-0.0076` n `6`; index avg `0.0249` n `27`; metal avg `-0.0149` n `20`; unknown avg `0.3721` n `1230`
- 4h: commodity avg `-0.0301` n `13`; crypto_alt avg `-0.2292` n `239`; crypto_major avg `0.207` n `8`; equity avg `0.4341` n `168`; fx avg `-0.0058` n `6`; index avg `0.0532` n `27`; metal avg `0.0105` n `20`; unknown avg `0.4831` n `1218`
- 24h: commodity avg `0.0601` n `13`; crypto_alt avg `-2.2156` n `239`; crypto_major avg `-0.7452` n `8`; equity avg `0.6876` n `168`; fx avg `-0.0071` n `6`; index avg `0.0924` n `27`; metal avg `0.0353` n `20`; unknown avg `0.8479` n `1055`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1666`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1485`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1391`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1351`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0946`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0886`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0782`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0712`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0596`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0571`, n `668`, weak_sample_signal
