# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T05:37:24.570542+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0128` n `13`; crypto_alt avg `-0.024` n `239`; crypto_major avg `-0.1297` n `8`; equity avg `-0.0597` n `168`; fx avg `-0.0043` n `6`; index avg `-0.0208` n `27`; metal avg `-0.0068` n `21`; unknown avg `36.7333` n `1265`
- 1h: commodity avg `0.0494` n `13`; crypto_alt avg `-0.2251` n `239`; crypto_major avg `-0.1921` n `8`; equity avg `-0.3543` n `168`; fx avg `0.001` n `6`; index avg `-0.0309` n `27`; metal avg `-0.0291` n `21`; unknown avg `11.2464` n `1257`
- 4h: commodity avg `0.3599` n `13`; crypto_alt avg `1.5581` n `239`; crypto_major avg `1.6901` n `8`; equity avg `0.3252` n `168`; fx avg `0.0152` n `6`; index avg `0.0413` n `27`; metal avg `0.2387` n `21`; unknown avg `6.0629` n `1237`
- 24h: commodity avg `-0.2955` n `13`; crypto_alt avg `2.4428` n `239`; crypto_major avg `1.6378` n `8`; equity avg `1.852` n `168`; fx avg `-0.1277` n `6`; index avg `0.1815` n `27`; metal avg `-0.3164` n `21`; unknown avg `5.2667` n `1041`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.0955`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0798`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0612`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.051`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0507`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0482`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0452`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0428`, n `668`, weak_sample_signal
- news_risk_score -> index_forward_1h_return_pct: corr `-0.0385`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0381`, n `668`, weak_sample_signal
