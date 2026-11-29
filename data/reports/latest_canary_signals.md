# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T11:52:27.051160+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0053` n `13`; crypto_alt avg `0.2706` n `239`; crypto_major avg `0.2659` n `8`; equity avg `0.1813` n `168`; fx avg `-0.0032` n `6`; index avg `0.0176` n `27`; metal avg `0.0157` n `20`; unknown avg `0.0381` n `1266`
- 1h: commodity avg `0.0202` n `13`; crypto_alt avg `0.7155` n `239`; crypto_major avg `1.1694` n `8`; equity avg `0.4135` n `168`; fx avg `-0.0135` n `6`; index avg `0.0326` n `27`; metal avg `0.0605` n `20`; unknown avg `2.0901` n `1256`
- 4h: commodity avg `-0.0076` n `13`; crypto_alt avg `-0.7317` n `239`; crypto_major avg `-0.6131` n `8`; equity avg `-0.189` n `168`; fx avg `-0.0121` n `6`; index avg `-0.0197` n `27`; metal avg `-0.0589` n `20`; unknown avg `375.946` n `1158`
- 24h: commodity avg `0.1096` n `13`; crypto_alt avg `-2.4476` n `239`; crypto_major avg `-0.6195` n `8`; equity avg `0.4684` n `168`; fx avg `-0.0045` n `6`; index avg `0.0741` n `27`; metal avg `-0.0617` n `20`; unknown avg `47.5666` n `1073`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1455`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1191`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1163`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1044`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0917`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0767`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0664`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0608`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0603`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0565`, n `668`, weak_sample_signal
