# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T10:22:32.051566+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0309` n `13`; crypto_alt avg `0.0429` n `240`; crypto_major avg `-0.0024` n `8`; equity avg `-0.0777` n `209`; fx avg `-0.0034` n `6`; index avg `-0.0123` n `27`; metal avg `-0.1131` n `21`; unknown avg `-0.1724` n `1507`
- 1h: commodity avg `0.0308` n `13`; crypto_alt avg `0.0905` n `240`; crypto_major avg `0.1628` n `8`; equity avg `0.1682` n `209`; fx avg `0.0249` n `6`; index avg `0.0091` n `27`; metal avg `-0.1459` n `21`; unknown avg `0.3388` n `1483`
- 4h: commodity avg `0.327` n `13`; crypto_alt avg `-0.4481` n `240`; crypto_major avg `-0.793` n `8`; equity avg `-0.4768` n `209`; fx avg `0.093` n `6`; index avg `-0.0392` n `27`; metal avg `-0.1402` n `21`; unknown avg `1.1107` n `1414`
- 24h: commodity avg `0.8719` n `13`; crypto_alt avg `2.0208` n `240`; crypto_major avg `2.9078` n `8`; equity avg `-0.9095` n `209`; fx avg `-0.0228` n `6`; index avg `-0.1673` n `27`; metal avg `0.8935` n `21`; unknown avg `16.9108` n `1091`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1645`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1634`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1389`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1365`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1181`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1166`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1024`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1002`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0975`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0963`, n `668`, weak_sample_signal
