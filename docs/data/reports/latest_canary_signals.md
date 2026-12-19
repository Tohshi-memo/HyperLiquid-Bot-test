# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T16:07:31.896112+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0024` n `13`; crypto_alt avg `-0.0113` n `240`; crypto_major avg `-0.1816` n `8`; equity avg `-0.0452` n `170`; fx avg `0.0021` n `6`; index avg `-0.0008` n `27`; metal avg `-0.0014` n `21`; unknown avg `0.5921` n `1252`
- 1h: commodity avg `-0.0016` n `13`; crypto_alt avg `0.1236` n `240`; crypto_major avg `-0.1891` n `8`; equity avg `-0.0449` n `170`; fx avg `0.0096` n `6`; index avg `-0.003` n `27`; metal avg `0.0004` n `21`; unknown avg `1.944` n `1244`
- 4h: commodity avg `0.0254` n `13`; crypto_alt avg `0.0519` n `240`; crypto_major avg `-0.1106` n `8`; equity avg `0.0083` n `170`; fx avg `0.0157` n `6`; index avg `0.0066` n `27`; metal avg `-0.0091` n `21`; unknown avg `1.4929` n `1246`
- 24h: commodity avg `-0.1929` n `13`; crypto_alt avg `3.4159` n `240`; crypto_major avg `4.3263` n `8`; equity avg `1.622` n `170`; fx avg `0.0573` n `6`; index avg `0.0743` n `27`; metal avg `0.2456` n `21`; unknown avg `26.7852` n `947`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.115`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0876`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0813`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0798`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0754`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0744`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0721`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0683`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0681`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0679`, n `668`, weak_sample_signal
