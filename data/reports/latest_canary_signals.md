# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T20:22:25.318590+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0105` n `13`; crypto_alt avg `-0.315` n `239`; crypto_major avg `-0.3627` n `8`; equity avg `-0.0545` n `168`; fx avg `0.0025` n `6`; index avg `-0.0078` n `27`; metal avg `-0.0101` n `21`; unknown avg `1.628` n `1265`
- 1h: commodity avg `-0.0522` n `13`; crypto_alt avg `-0.3954` n `239`; crypto_major avg `-0.4235` n `8`; equity avg `0.1406` n `168`; fx avg `0.003` n `6`; index avg `0.012` n `27`; metal avg `0.0017` n `21`; unknown avg `11.4489` n `1245`
- 4h: commodity avg `0.0607` n `13`; crypto_alt avg `0.0779` n `239`; crypto_major avg `0.0193` n `8`; equity avg `0.3918` n `168`; fx avg `-0.019` n `6`; index avg `0.0108` n `27`; metal avg `0.0557` n `20`; unknown avg `2.9497` n `1209`
- 24h: commodity avg `0.0087` n `13`; crypto_alt avg `0.6906` n `239`; crypto_major avg `1.6114` n `8`; equity avg `2.008` n `168`; fx avg `0.0108` n `6`; index avg `0.2105` n `27`; metal avg `0.0937` n `20`; unknown avg `120.1909` n `1034`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1622`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.151`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.134`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1334`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0948`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0922`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0762`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0671`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0639`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0618`, n `668`, weak_sample_signal
