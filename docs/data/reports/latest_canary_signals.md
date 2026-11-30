# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T01:52:24.318254+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0795` n `13`; crypto_alt avg `0.224` n `239`; crypto_major avg `0.4133` n `8`; equity avg `0.3456` n `168`; fx avg `-0.0382` n `6`; index avg `0.0283` n `27`; metal avg `0.0113` n `21`; unknown avg `0.142` n `1263`
- 1h: commodity avg `0.1317` n `13`; crypto_alt avg `-0.0572` n `239`; crypto_major avg `-0.3613` n `8`; equity avg `-0.3474` n `168`; fx avg `-0.0187` n `6`; index avg `-0.0221` n `27`; metal avg `0.019` n `21`; unknown avg `3.2348` n `1251`
- 4h: commodity avg `-0.0363` n `13`; crypto_alt avg `0.6093` n `239`; crypto_major avg `0.834` n `8`; equity avg `0.3775` n `168`; fx avg `0.0045` n `6`; index avg `0.0743` n `27`; metal avg `0.15` n `21`; unknown avg `869.8658` n `1161`
- 24h: commodity avg `-0.1109` n `13`; crypto_alt avg `0.3411` n `239`; crypto_major avg `1.2039` n `8`; equity avg `1.5732` n `168`; fx avg `0.0275` n `6`; index avg `0.2186` n `27`; metal avg `0.106` n `20`; unknown avg `183.3815` n `978`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1552`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1544`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1325`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1257`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0993`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0852`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0698`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0663`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0623`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0593`, n `668`, weak_sample_signal
