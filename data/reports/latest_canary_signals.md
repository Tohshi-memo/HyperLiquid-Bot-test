# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T08:22:29.386615+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.049` n `13`; crypto_alt avg `0.064` n `240`; crypto_major avg `0.0918` n `8`; equity avg `0.0878` n `209`; fx avg `0.0323` n `6`; index avg `0.0083` n `27`; metal avg `0.0789` n `21`; unknown avg `0.1936` n `1505`
- 1h: commodity avg `-0.0056` n `13`; crypto_alt avg `0.0066` n `240`; crypto_major avg `-0.0222` n `8`; equity avg `-0.0756` n `209`; fx avg `-0.0191` n `6`; index avg `-0.006` n `27`; metal avg `-0.0265` n `21`; unknown avg `1.8753` n `1443`
- 4h: commodity avg `0.0336` n `13`; crypto_alt avg `-0.2804` n `240`; crypto_major avg `-0.3414` n `8`; equity avg `-0.5478` n `209`; fx avg `-0.0241` n `6`; index avg `-0.0618` n `27`; metal avg `-0.1872` n `21`; unknown avg `2.4849` n `1406`
- 24h: commodity avg `0.4335` n `13`; crypto_alt avg `2.2635` n `240`; crypto_major avg `3.1248` n `8`; equity avg `-0.691` n `209`; fx avg `-0.1245` n `6`; index avg `-0.1576` n `27`; metal avg `0.8987` n `21`; unknown avg `15.941` n `1089`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1685`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1641`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1407`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1332`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1171`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1164`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1075`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1048`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0997`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0994`, n `668`, weak_sample_signal
